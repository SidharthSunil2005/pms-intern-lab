# Solution to problems in README.md file

## Seeded Defects

### D1. packages/domain/src/stay.ts (checkout dates count as occupied)

The checkout dates count as occupied. So to solve this the `overlaps()` used `<=` which counts the checkout date as occupied. So by changing it into `<` the checkout date will be free. The code must be:

```ts
a.from < b.to && b.from < a.to
```

### D2. apps/api/src/bookings/bookings.controller.ts (checkout before check-in)

The booking allowed checkout before check-in and also allowed same-day check-in and checkout. To solve this, validation is added to check the dates before sending the request to the database.The ".superRefine()" is added after the "createBookingInput" schema:

```ts
.superRefine((d, ctx) =>
  checkStayDates(
    ctx,
    d.checkIn,
    d.checkOut,
    "checkIn",
    "checkOut",
    MAX_STAY_NIGHTS
  )
)
```

This checks the check-in and checkout dates, makes sure the stay is not more than 30 nights, and returns validation errors for invalid dates. The booking window also checks that the check-in date is not more than 365 days ahead and uses the Asia/Kolkata date as today instead of UTC.

### D3. apps/api/src/bookings/booking.service.ts (concurrent booking)
This has 4 steps.They are:

**1. Adding Transaction Database**
The problem is that two users can try to book the same room at the same time. Both users may see the room as available before either booking is inserted. This can cause a database error.
To solve this, the booking operations are placed inside a transaction. The relevant `this.db` references inside the transaction are changed to `tx`.

```ts
await this.db.transaction(async (tx) => {
```

**2. Room locking system**

Inside the transaction in `createBooking()` add this line:

```ts
await tx
  .select({ id: rooms.id })
  .from(rooms)
  .where(and(
    eq(rooms.propertyId, property.id),
    eq(rooms.roomTypeId, input.roomTypeId),
    eq(rooms.status, "in_service"),
  ))
  .orderBy(rooms.id)
  .for("update");
```

This will lock the room while booking is being processed.

**3. Updating the `findFreeRoom()` function**

Inside this function change the `this.db` reference with `db`.

```ts
private async findFreeRoom(
  db: Pick<Database, "select">,
  propertyId: number,
  roomTypeId: number,
  checkIn: string,
  checkOut: string,
)
```

Then in `createBooking()` pass the transaction as the database connection:

```ts
this.findFreeRoom(
  tx,
  property.id,
  input.roomTypeId,
  input.checkIn,
  input.checkOut
);
```

**4. Database Error Handling**

In the booking operations, add a try-catch block using the following code:

```ts
let bookingId: number;

try {
  bookingId = await this.db.transaction(async (tx) => {
    // Booking operations
  });
} catch (error) {
  const dbError = error as {
    code?: string;
    cause?: { code?: string };
  };

  if (
    dbError.code === "23P01" ||
    dbError.cause?.code === "23P01"
  ) {
    throw new DomainError(
      "sold_out",
      "No room of that category is free for those dates",
      409
    );
  }

  throw error;
}
```

The PostgreSQL error code `23P01` is caught and converted into a DomainError with HTTP status code 409. So instead of returning HTTP 500, the API returns HTTP 409 Conflict, informing the user that the room is unavailable.

---

# Solution to problems in TASKS.md

### 1. Why is SELECT ... FOR UPDATE not enough when choosing a free room?

FOR UPDATE locks only existing room rows. It cannot lock a booking that has not been created yet. So two users can both see the room as free.The database exclusion constraint allows only one overlapping booking. The losing request retries and gets a 409 error if no room is available.

### 2. What happens if the process crashes between bookings and booking_events?

Both inserts happen inside the same transaction. If the process crashes before the transaction is committed, both inserts are rolled back. So a booking cannot be saved without its corresponding event.

### 3. How does a stale hold get released without a cron job?

The system calls releaseExpiredHolds() when someone creates a booking, creates a room block, or confirms a booking. Expired holds are cancelled and an event is recorded. The availability endpoint also treats expired holds as free.

### 4. Why is the exclusion constraint needed if the service already checks availability?

The availability check and the insert are separate operations. Another request can come between them and try to book the same room.The exclusion constraint is the final database-level protection against overlapping bookings. It prevents two users from booking the same room for overlapping dates, even when requests happen at the same time.




