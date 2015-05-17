## Test Cases for 18/05/2015

### RequestHotelInfo

#### Test Case 1

- **Description** _Initiator_ sends a `QUERY_REF` message with no `RequestHotelInfo`.
- **Expectation** _Responder_ replies with `NOT_UNDERSTOOD` to signify the message is not well constructed.

#### Test Case 2

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelInfo` that has `numberOfDays` lower than or equal to zero (0).
- **Expectation** _Responder_ replies with `NOT_UNDERSTOOD` to signify the message is not well constructed.

#### Test Case 3

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelInfo` that has `startDate` lower than or equal to the current _unix time_ in seconds (http://en.wikipedia.org/wiki/Unix_time).
- **Expectation** _Responder_ replies with `NOT_UNDERSTOOD` to signify the message is not well constructed.

#### Test Case 4

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelInfo` that has: `numberOfDays` greater than zero (0) and `startDate` greater than current _UTC_ time.
- **Expectation** _Responder_ replies with an `INFORM` message with a `HotelInfo` that has: `totalPrice` to any given Float and `roomAvailability` set to either `true` or `false` depending on the `Hotel`s inner logic.

### RequestHotelBooking

> **IMPORTANT** since `RequestHotelBooking` shares fields with `RequestHotelInfo`; the **Test Cases 1, 2 and 3 apply** to this protocol replacing occurrences of `RequestHotelInfo` by `RequestHotelBooking`.

#### Test Case 5

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelBooking` that has no `requestingClient`.
- **Expectation** _Responder_ replies with `NOT_UNDERSTOOD` to signify the message is not well constructed.

#### Test Case 6

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelBooking` that has no `clientId` inside the `requestingClient`.
- **Expectation** _Responder_ replies with `NOT_UNDERSTOOD` to signify the message is not well constructed.

#### Test Case 7

- **Description** _Initiator_ sends a `QUERY_REF` message with a `RequestHotelBooking` that has: `numberOfDays` greater than zero (0), `startDate` greater than current _UTC_ time and `requestingClient` with a `clientId`.
- **Expectation** _Responder_ replies with an `INFORM` message with a `BookInfo` that has a `price` set to any given Float which could or could not match a previous `totalPrice` from a `RequestHotelInfo` _QUERY_REF_.
