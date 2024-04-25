## API Documentation

### Session

<ins>LOG IN</ins>

Logs a user into an account with the correct credentials.

* METHOD: POST
* URL: /api/session/
* Headers: {"Content-Type": "application/json"}
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json
 {
    "id": 1,
    "firstName": "Mike",
    "email": "demo@user.net",
    "agent": null,
    "owner": true,
 }
 ```
 * Error response:
   * Status Code: 401
   * Headers:
   * Content-Type: application/json
   * Body:

    ```json
    {
      "msg": "Invalid credentials"
    }
    ```

<ins>LOG OUT</ins>

Logs a user out of their account.

* METHOD: DELETE
* URL: /api/session/
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json
 {
    "message": "success"
 }
 ```


### Shops

#### <ins>Get All User's Shops</ins>

Provides a simple list of all the users shops with no associations, for dropdowns.

* METHOD: GET
* URL: /api/shops/ownerAll
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json
 { "Shops": [
 {
    "id": 1,
    "name": "Mike's Shop",
    "address": "123 Fake St",
    "city": "Washington",
    "state": "DC"
    },
    {
    "id": 2,
    "name": "Mike's Other Shop",
    "address": "456 Fake St",
    "city": "Washington",
    "state": "DC"
    },
 ]
 }
 ```

 ###$ <ins>Get Shop Hub</ins>

Provides all the details necessary to populate the shop hub, including current listings and a review aggregate for the shops.

* METHOD: GET
* URL: /api/shops/home
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json
 { "Shops": [
 {
    "id": 1,
    "name": "Mike's Shop",
    "address": "123 Fake St",
    "city": "Washington",
    "state": "DC",
    "avgRating": 3,
    "Listings": [{
        "id": 1,
        "shopId": 1,
        "ownerId": 1,
        "description": "Stuff for sale",
        "price": "Best offer",
        "image": "www.fakeimage/1.jpg"
    }]
    },
    {
    "id": 2,
    "name": "Mike's Other Shop",
    "address": "456 Fake St",
    "city": "Washington",
    "state": "DC",
    "avgRating": 4,
    },
 ]
 }
 ```

####  <ins>Get Shop Details by Shop Id</ins>

Provides details for a single shop.

* METHOD: GET
* URL: /api/shops/:shopId
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json

 {
    "id": 1,
    "name": "Mike's Shop",
    "address": "123 Fake St",
    "city": "Washington",
    "state": "DC",
    "avgRating": 3,
    "Listings": [{
        "id": 1,
        "shopId": 1,
        "ownerId": 1,
        "description": "Stuff for sale",
        "price": "Best offer",
        "image": "www.fakeimage/1.jpg"
    }]
    }

 ```

  #### <ins>Edit Shop Details by Shop Id</ins>

Provides details for a single shop.

* METHOD: PUT
* URL: /api/shops/:shopId
* Headers: {"Content-Type": "application/json"}
* Body:
```json
  {
    "name": "Mike's New Shop",
    "address": "789 Fake St",
    "city": "Washington",
    "state": "DC",
  }
  ```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json

 {
    "id": 1,
    "ownerId": 1,
    "name": "Mike's New Shop",
    "address": "789 Fake St",
    "city": "Washington",
    "state": "DC",
 }

 ```

  #### <ins>Create New Shop</ins>

Adds a new shop to the database.

* METHOD: POST
* URL: /api/shops/new
* Headers: {"Content-Type": "application/json"}
* Body:
```json
  {
    "name": "Mike's New Shop",
    "address": "789 Fake St",
    "city": "Washington",
    "state": "DC",
  }
  ```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json

 {
    "id": 1,
    "ownerId": 1,
    "name": "Mike's New Shop",
    "address": "789 Fake St",
    "city": "Washington",
    "state": "DC",
    "createdOn": "3/15/24"
 }

 ```

  #### <ins>Delete a Shop</ins>

Deletes a shop (or location) from the database.

* METHOD: DELETE
* URL: /api/shops/:shopId
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
```json

 {
    "message": "Sucessfully deleted."
 }

 ```

### Listings

#### <ins>Get all open Listings for current Vendor</ins>

* METHOD: GET
* URL : /api/listings/open
* Authentication Required, Vendor Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  [
    {
        "id": 15,
        "shopId": 1,
        "ownerId": 1,
        "description": "stff",
        "price": "Best offer",
        "open": true,
        "seen": false,
        "highest": 20,
        "createdAt": "2024-03-30T23:07:51.040Z",
        "updatedAt": "2024-03-30T23:32:18.429Z",
        "Shop": {
            "name": "Mike's Mufflers",
            "address": "123 Fake St",
            "city": "Los Angeles",
            "state": "CA",
            "phone": "1-111-111-1111"
        },
        "Bids": [
            {
                "id": 8,
                "offer": 20,
                "agentId": 1,
                "listingId": 15,
                "accepted": false,
                "acceptedOn": null,
                "message": null,
                "seen": false,
                "createdAt": "2024-03-30T23:32:18.426Z",
                "updatedAt": "2024-03-30T23:32:18.426Z",
                "Agent": {
                    "id": 1,
                    "userId": 2,
                    "license": "1",
                    "city": "LA",
                    "state": "CA",
                    "name": "Keenan's Cores",
                    "createdAt": "2024-03-27T23:06:30.061Z",
                    "updatedAt": "2024-03-27T23:06:30.061Z"
                }
            }
        ],
        "Images": []
    },
    {
        "id": 14,
        "shopId": 1,
        "ownerId": 1,
        "description": "more stuff",
        "price": "60",
        "open": false,
        "seen": false,
        "highest": 40,
        "createdAt": "2024-03-30T19:59:11.373Z",
        "updatedAt": "2024-03-30T23:32:38.502Z",
        "Shop": {
            "name": "Mike's Mufflers",
            "address": "123 Fake St",
            "city": "Los Angeles",
            "state": "CA",
            "phone": "1-111-111-1111"
        },
        "Bids": [
            {
                "id": 5,
                "offer": 40,
                "agentId": 1,
                "listingId": 14,
                "accepted": true,
                "acceptedOn": "2024-03-30T23:32:38.499Z",
                "message": null,
                "seen": false,
                "createdAt": "2024-03-30T20:08:04.970Z",
                "updatedAt": "2024-03-30T23:32:38.499Z",
                "Agent": {
                    "id": 1,
                    "userId": 2,
                    "license": "1",
                    "city": "LA",
                    "state": "CA",
                    "name": "Keenan's Cores",
                    "createdAt": "2024-03-27T23:06:30.061Z",
                    "updatedAt": "2024-03-27T23:06:30.061Z"
                }
            }
        ],
        "Images": []
    }
    ]

  ```
#### <ins>Get all open Listings for Agent</ins>

* METHOD: GET
* URL : /api/listings/feed
* Authentication Required, Agent Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {

    "listings": [
        {
            "id": 10,
            "shopId": 1,
            "ownerId": 1,
            "description": "more stuff",
            "price": "80",
            "open": true,
            "seen": true,
            "highest": null,
            "createdAt": "2024-03-30T19:12:19.130Z",
            "updatedAt": "2024-03-30T19:12:19.130Z",
            "Images.url": "https://heapmobile.s3.amazonaws.com/1711825939013.jpg",
            "Shop.city": "Los Angeles",
            "Shop.state": "CA"
        },
        {
            "id": 11,
            "shopId": 1,
            "ownerId": 1,
            "description": "more stuff again",
            "price": "40",
            "open": true,
            "seen": true,
            "highest": null,
            "createdAt": "2024-03-30T19:13:08.764Z",
            "updatedAt": "2024-03-30T19:13:08.764Z",
            "Images.url": "https://heapmobile.s3.amazonaws.com/1711825988661.jpg",
            "Shop.city": "Los Angeles",
            "Shop.state": "CA"
        }
  ],
  "details": {
        "count": 8,
        "size": 5,
        "page": 1
    }
  }

  ```

#### <ins>Get a Listing's details by id</ins>

* METHOD: GET
* URL : /api/listings/:listingId
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "id": 14,
    "shopId": 1,
    "ownerId": 1,
    "description": "more stuff",
    "price": "60",
    "open": false,
    "seen": false,
    "highest": 40,
    "createdAt": "2024-03-30T19:59:11.373Z",
    "updatedAt": "2024-03-30T23:32:38.502Z",
    "Bids": [
        {
            "id": 5,
            "offer": 40,
            "agentId": 1,
            "listingId": 14,
            "accepted": true,
            "acceptedOn": "2024-03-30T23:32:38.499Z",
            "message": null,
            "seen": false,
            "createdAt": "2024-03-30T20:08:04.970Z",
            "updatedAt": "2024-03-30T23:32:38.499Z"
        }
    ],
    "Shop": {
        "id": 1,
        "ownerId": 1,
        "name": "Mike's Mufflers",
        "address": "123 Fake St",
        "city": "Los Angeles",
        "state": "CA",
        "phone": "1-111-111-1111"
    },
    "Images": [],
  }
  ```
#### <ins>Agent posts Bid to Listing</ins>

* METHOD: POST
* URL : /api/listings/:listingId/bids
* Authorization required, Agent Role Required
* Headers: {"Content-Type": "application/json"}
* Body:
```json
  {
    "offer": 20
  }
```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "msg": "Your bid of $20 has been placed."
  }
  ```

#### <ins>Create new listing</ins>

* METHOD: POST
* URL : /api/listings/new
* Authorization required, Vendor Role Required
* Headers: {"Content-Type": "application/json"}
* Body:
```json
  {
    "shopId": 1,
    "ownerId": 1,
    "description": "items for sale",
    "price": 20
  }
```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
   {
    "open": true,
    "seen": true,
    "highest": null,
    "id": 29,
    "shopId": 1,
    "ownerId": 1,
    "description": "items for sale",
    "price": "20",
    "updatedAt": "2024-04-25T01:32:24.852Z",
    "createdAt": "2024-04-25T01:32:24.852Z"
  }
  ```

#### <ins>Close a listing (Successful sale)</ins>

Deletes a listing and converts it to a Closed Listing, while deleting all other information and associated child records (images, bids, messages).

* METHOD: DELETE
* URL : /api/:listingId/close
* Authorization required, Vendor Role Required
* Headers: {"Content-Type": "application/json"}
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "msg": "Listing closed"
  }
  ```

#### <ins>Delete a listing (No sale)</ins>

Deletes a listing without converting it to a Closed Listing. Deletes all associated child records (images, bids, messages).

* METHOD: DELETE
* URL : /api/:listingId
* Authorization required, Vendor Role Required
* Headers: {"Content-Type": "application/json"}
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "msg": "Successfully deleted"
  }
  ```

#### <ins>Edit a listing</ins>

The frontend will send multi-part form data to handle the image uploads. If the edited Address differs from the address where the listing is located in the database, heap will create a new location and assign the listing to that location. Otherwise, provided with updated information (price, description), the server performs a simple edit and returns the edited details.

* METHOD: PUT
* URL : /api/:listingId
* Authorization required, Vendor Role Required
* Headers: {"Content-Type": "application/json"}
* Body:
  ```json
   {
    "description": "stuff for sale",
    "price": 30
    }
  ```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json

    {
    "open": true,
    "seen": true,
    "highest": null,
    "id": 29,
    "shopId": 1,
    "ownerId": 1,
    "description": "stuff for sale",
    "price": "30"
  }

  ```

### Bids

#### <ins>Get all open bids</ins>

Get all bids on open listings made by the current Agent.

* METHOD: GET
* URL : /api/bids/open
* Authorization required, Agent Role Required
* Headers: {"Content-Type": "application/json"}
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  [
    {
        "id": 8,
        "offer": 20,
        "agentId": 1,
        "listingId": 15,
        "accepted": false,
        "acceptedOn": null,
        "message": null,
        "seen": false,
        "createdAt": "2024-03-30T23:32:18.426Z",
        "updatedAt": "2024-03-30T23:32:18.426Z",
        "Listing.id": 15,
        "Listing.ownerId": 1,
        "Listing.description": "stff",
        "Listing.price": "Best offer",
        "Listing.open": true,
        "Listing.highest": 20,
        "Listing.createdAt": "2024-03-30T23:07:51.040Z",
        "Listing.updatedAt": "2024-03-30T23:32:18.429Z",
        "Listing.Shop.id": 1,
        "Listing.Shop.city": "Los Angeles",
        "Listing.Shop.state": "CA"
    },
    {
        "id": 11,
        "offer": 20,
        "agentId": 1,
        "listingId": 13,
        "accepted": false,
        "acceptedOn": null,
        "message": null,
        "seen": false,
        "createdAt": "2024-04-01T05:09:54.487Z",
        "updatedAt": "2024-04-01T05:09:54.487Z",
        "Listing.id": 13,
        "Listing.ownerId": 1,
        "Listing.description": "a gigantic amoutn of stuff",
        "Listing.price": "300",
        "Listing.open": true,
        "Listing.highest": 20,
        "Listing.createdAt": "2024-03-30T19:13:27.676Z",
        "Listing.updatedAt": "2024-04-01T05:09:54.496Z",
        "Listing.Shop.id": 1,
        "Listing.Shop.city": "Los Angeles",
        "Listing.Shop.state": "CA"
    }]

  ```
#### <ins>Get Agent's Bid History</ins>

Retrieve records for an agent's won bids.

* METHOD: GET
* URL : /api/bids/history
* Authorization required, Agent Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    [
      {
        "offer": 20,
        "agentId": 1,
        "listingId": 1,
        "createdAt": "2024-03-30T19:13:27.676Z",
        "updatedAt": "2024-03-30T19:13:27.676Z"
      },
      {
        "offer": 145,
        "agentId": 1,
        "listingId": 3,
        "createdAt": "2024-03-30T19:13:27.676Z",
        "updatedAt": "2024-03-30T19:13:27.676Z"
      },
    ]
  ```
#### <ins>Accept Bid</ins>

An owner can accept a bid for one of their listings.

* METHOD: PATCH
* URL : /api/bids/:bidId
* Authorization required, Vendor Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "msg": "Bid Accepted"
  }
  ```

#### <ins>Revoke Bid</ins>

After a bid has been accepted for 2 hours, a vendor may opt to revoke that bid and choose one from another agent or open up bidding again.

* METHOD: PATCH
* URL : /api/bids/:bidId
* Authorization required, Vendor Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    {
      "msg": "Bid Accepted"
    }
  ```

#### <ins>Edit Bid</ins>

Provided a bid has not been accepted yet, an agent can edit their bid.

* METHOD: PUT
* URL : /api/bids/:bidId
* Authorization required, Agent Role Required
* Headers: {"Content-Type": "application/json"}
* Body:
  ```json
  {
    "offer": 30
  }
  ```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
        "offer": 30,
        "agentId": 1,
        "listingId": 3,
        "createdAt": "2024-03-30T19:13:27.676Z",
        "updatedAt": "2024-03-30T19:13:27.676Z"
  }
  ```

#### <ins>Delete a Bid</ins>

Provided a bid has not been accepted yet, an agent can delete their bid.

* METHOD: DELETE
* URL : /api/bids/:bidId
* Authorization required, Agent Role Required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
       "msg": "Successfully deleted"
  }
  ```

### Messages

#### <ins>Inbox/Outbox</ins>

Sorts all a user's current messages by incoming/outgoing.

* METHOD: GET
* URL : /api/messages/
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    {
      "inbox": [
        {
        "content" : "On my way to pick that up.",
        "bidId": 4,
       "fromId": 2,
        "toId": 1
        }
      ],
      "outbox": [
        {
          {
        "content" : "I have accepted your bid",
        "bidId": 4,
        "fromId": 1,
        "toId": 2
        }
        }
      ]
    }
  ```

#### <ins>Get replychain</ins>

Grabs all replies in a message chain for a given bid.

* METHOD: GET
* URL : /api/messages/replies/:bidId
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    [
      {
      "content" : "On my way to pick that up.",
      "bidId": 4,
      "fromId": 2,
      "toId": 1
      },
      {
      "content" : "I have accepted your bid",
      "bidId": 4,
      "fromId": 1,
      "toId": 2
      }
    ]
  ```


#### <ins>Send a message</ins>
Sends a message to another user as long as there is an open bid between them.

* METHOD: POST
* URL : /api/messages/send
* Authentication required
* Body:
  ```json
  {
    "content" : "ok on my way",
    "bidId": 4,
    "toId": 1
  }
  ```
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    {
      "content" : "On my way to pick that up.",
      "bidId": 4,
      "fromId": 2,
      "toId": 1,
      "createdAt": "2024-03-30T19:13:27.676Z",
      "updatedAt": "2024-03-30T19:13:27.676Z"
      },
  ```

#### <ins>Delete a message</ins>

Delete a message as long as the user trying to delete it is the recipient.

* METHOD: DELETE
* URL : /api/messages/:messageId
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {"message": "Successfully deleted"}
  ```

### AGENT

#### <ins>Agent Home</ins>

Delivers the information for the agent splash page in one endpoint.

* METHOD: GET
* URL : /api/agent/home
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "id": 2,
    "firstName": "Keenan",
    "lastName": "Allen",
    "email": "user1@user.io",
    "profileImg": "",
    "agent": true,
    "owner": null,
    "phone": null,
    "Recipient": [],
    "Agent": {
        "id": 1,
        "userId": 2,
        "license": "1",
        "city": "LA",
        "state": "CA",
        "name": "Keenan's Cores",
        "createdAt": "2024-03-27T23:06:30.061Z",
        "updatedAt": "2024-03-27T23:06:30.061Z",
        "Bids": [
            {
                "id": 5,
                "offer": 40,
                "agentId": 1,
                "listingId": 14,
                "accepted": true,
                "acceptedOn": "2024-03-30T23:32:38.499Z",
                "message": null,
                "seen": false,
                "createdAt": "2024-03-30T20:08:04.970Z",
                "updatedAt": "2024-03-30T23:32:38.499Z",
                "Listing": {
                    "id": 14,
                    "shopId": 1,
                    "ownerId": 1,
                    "description": "more stuff",
                    "price": "60",
                    "open": false,
                    "seen": false,
                    "highest": 40,
                    "createdAt": "2024-03-30T19:59:11.373Z",
                    "updatedAt": "2024-03-30T23:32:38.502Z",
                    "Shop": {
                        "id": 1,
                        "ownerId": 1,
                        "name": "Mike's Mufflers",
                        "address": "123 Fake St",
                        "city": "Los Angeles",
                        "state": "CA",
                        "phone": "1-111-111-1111"
                    }
                }
            }
        ]
    }
  }
  ```
#### <ins>Agent Current Bids</ins>

Shows all an agent's current bids.

* METHOD: GET
* URL : /api/agent/currentBids
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  [
    {
        "id": 8,
        "offer": 20,
        "agentId": 1,
        "listingId": 15,
        "accepted": false,
        "acceptedOn": null,
        "message": null,
        "seen": false,
        "createdAt": "2024-03-30T23:32:18.426Z",
        "updatedAt": "2024-03-30T23:32:18.426Z"
    },
    {
        "id": 5,
        "offer": 40,
        "agentId": 1,
        "listingId": 14,
        "accepted": true,
        "acceptedOn": "2024-03-30T23:32:38.499Z",
        "message": null,
        "seen": false,
        "createdAt": "2024-03-30T20:08:04.970Z",
        "updatedAt": "2024-03-30T23:32:38.499Z"
    }
    ]
  ```

#### <ins>Agent History</ins>

Shows all an agent's winning bids.

* METHOD: GET
* URL : /api/agent/history
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
   ```json
    [
      {
        "offer": 20,
        "agentId": 1,
        "listingId": 1,
        "createdAt": "2024-03-30T19:13:27.676Z",
        "updatedAt": "2024-03-30T19:13:27.676Z"
      },
      {
        "offer": 145,
        "agentId": 1,
        "listingId": 3,
        "createdAt": "2024-03-30T19:13:27.676Z",
        "updatedAt": "2024-03-30T19:13:27.676Z"
      },
    ]
  ```

### VENDOR

#### <ins>Vendor Home</ins>

Delivers the information for the vendor splash page in one endpoint.

* METHOD: GET
* URL : /api/vendor/home
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
  {
    "shops": [
        {
            "id": 6,
            "ownerId": 1,
            "name": "different place",
            "address": "testing ave",
            "city": "testville",
            "state": "testas",
            "phone": "",
            "avgRating": null
        },
        {
            "id": 1,
            "ownerId": 1,
            "name": "Mike's Mufflers",
            "address": "123 Fake St",
            "city": "Los Angeles",
            "state": "CA",
            "phone": "1-111-111-1111",
            "avgRating": "3.50"
        }],
         "listings": [
        {
            "id": 10,
            "shopId": 1,
            "ownerId": 1,
            "description": "more stuff",
            "price": "80",
            "open": true,
            "seen": true,
            "highest": null,
            "createdAt": "2024-03-30T19:12:19.130Z",
            "updatedAt": "2024-03-30T19:12:19.130Z"
        },
        {
            "id": 11,
            "shopId": 1,
            "ownerId": 1,
            "description": "more stuff again",
            "price": "40",
            "open": true,
            "seen": true,
            "highest": null,
            "createdAt": "2024-03-30T19:13:08.764Z",
            "updatedAt": "2024-03-30T19:13:08.764Z"
        }],
        "messages": [
          {
            "id": 11,
            "toId": 1,
            "fromId": 2,
            "bidId": 5,
            "seen": true,
            "content": "hey",
            "createdAt": "2024-03-31T04:09:26.386Z",
            "updatedAt": "2024-04-19T00:09:11.612Z"
        }
        ]
  }


  ```
#### <ins>Vendor History</ins>

Delivers the information for the vendor Listing history.

* METHOD: GET
* URL : /api/vendor/history
* Authentication required
* On Success:
  * Status Code: 200
  * Headers: {"Content-Type": "application/json"}
  * Body:
  ```json
    {
    "History": [
        {
            "id": 1,
            "shopId": 1,
            "ownerId": 1,
            "winningBid": 5,
            "agentId": 1,
            "listedOn": "2024-03-27T23:06:30.137Z",
            "createdAt": "2024-03-30T23:14:03.020Z",
            "updatedAt": "2024-03-30T23:14:03.020Z"
        },
        {
            "id": 2,
            "shopId": 2,
            "ownerId": 1,
            "winningBid": 20,
            "agentId": 1,
            "listedOn": "2024-03-27T23:06:30.137Z",
            "createdAt": "2024-03-30T23:15:38.574Z",
            "updatedAt": "2024-03-30T23:15:38.574Z"
        }]
    }
  ```