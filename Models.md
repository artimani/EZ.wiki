###  [User]
     {
      "name" (string),
      "phoneNumbers" : ([_id]),
     } 
###  [Registration(embedded)]
     {
       "owner": {
                 "kind": {type: String, required: true, enum: ['Operator']},
                 "item": { type: schema.ObjectId, refPath: "owner.kind" }
                }
       "firstName": {type: String, required: true},
       "lastName": {type: String, required: true},
       "phoneNumbers": {type: String, required: true},
       "email": {type: String, required: true},      
       "addressesLine1": {type: String, required: true},
       "addressesLine2": {type: String, required: false},
       "city": {type: String, required: true},
       "province": {type: String, required: false},
       "state": {type: String, required: false},
       "country": {type: String, required: true},
       "postalCode": {type: String, required: true},
       "paymentMethod": {type: schema.ObjectId, ref: 'Payment'},
      }
###  [Verification (embedded)]
     {
     }
###  [Payment (embedded)]
     {
      "owner": {
                kind: (enum["Operator"]),
                item: (_id) the id of the owner
               }
      "cardNumber": {type: String, required: true},
      "expireDate": {type: String, required: true},
      "securityCode": {type: String, required: true},
     }
###  [Location (embedded)]
     {
       "owner": {
                kind: (enum["Operator,Employee,User"]),
                item: (_id) the id of the owner
      "type": {type: String, required: true, enum: ['Point']},
      "coordinates": [{type: Number, required: true}]
     }
###  [CorrectLocation]
     {
     }
###  [Service]
     {
     }
###  [ServiceAvailability]
     {
     }
###  [Reservation]
     {
     }
###  [Alert]
     {
     "content" (string, media),
     "content-type" (enum["text", "media"]),
     "sender": {
                kind: (enum["user", "operator", "employee"]),
                item: (_id: The senders id )
               }
     "status" (enum["Moving", "Arrived", "Engaged", "Canceled", "Finished","Delayed","Help"])
     }
###  [Ranking]
     {
     }
###  [Invitation]
     {
     }
###  [PromoCode (embedded)]
     {
     }
###  [Claim]
     {
     }

###  [Employee]
     {
     }
###  [Statuses]
       {
        "Moving": Means that the employee is start moving to the requested destination.
        "Arrived": Means that the employee is arrived at requested destination.
        "Engaged": Means the employee is starting services.
        "Finished": Means the employee is finished services.
        "Canceled": Means the employee is canceled services.
        "Delayed": Means the employee is not on time for a service.
        "Help": Means that employee need further assistance from Operator.
      }

###  [Operator]
     {
     }
###  [Assets]
     {
      "type": (enum["image" , "video", "audio"]),
      "addressId" (_id),
      "owner": {
       kind: (enum["user", "operator"]),
       item: (_id) the id of the owner
     }
