
###  [Registration(embedded)]
     {
       "Owner": {
                 "kind": {type: String, required: true, enum: ['Operator']},
                 "item": { type: schema.ObjectId, refPath: "owner.kind" }
                }
       "FirstName": {type: String, required: true},
       "LastName": {type: String, required: true},
       "PhoneNumbers": {type: String, required: true},
       "Email": {type: String, required: true},      
       "AddressesLine1": {type: String, required: true},
       "AddressesLine2": {type: String, required: false},
       "City": {type: String, required: true},
       "Province": {type: String, required: false},
       "State": {type: String, required: false},
       "Country": {type: String, required: true},
       "PostalCode": {type: String, required: true},
       "PaymentMethod": {type: schema.ObjectId, ref: 'Payment'},
      }
###  [Verification (embedded)]
     {
      phone validation through verification code and email validation through link
      
      "PhoneVerif" : ([_id]),
      "EmailVerif" : ([_id]),
     }
###  [Payment (embedded)]
     {
      In this Part User should be able to Register/Modify/Delete the payment method
      
      "Owner": {
                kind: (enum["Operator"]),
                item: (_id) the id of the owner
               }
      "CardNumber": {type: String, required: true},
      "ExpireDate": {type: String, required: true},
      "SecurityCode": {type: String, required: true},
      "PayHistory":{
                         "Owner": {
                                   kind: (enum["Operator","User"]),
                                   item: (_id) the id of the owner
                                  }
                       }
      "PayModif":{
                         "Owner": {
                                   kind: (enum["Operator","User"]),
                                   item: (_id) the id of the owner
                                  }
                       }
       "PayBack" {}
     }
###  [PicAnalysis(embedded)]
     {
      In this Part user must be able to take a photo of card and system import the data to the application
     }
###  [User]
     {
      In this part user have access to his space,

      "Name" :(string),
      "PhoneNumbers" : ([_id]),
     } 
###  [Location (embedded)]
     {
       "UserLocation":{
               "type": {type: String, required: true, enum: ['Point']},
               "coordinates": [{type: Number, required: true}]
                     },
        "EmpLocation":{
               "type": {type: String, required: true, enum: ['Point']},
               "coordinates": [{type: Number, required: true}]
                     },
     }
###  [CorrectLocation]
     {
      "CorUserLoc":{
               "type": {type: String, required: true, enum: ['Point']},
               "coordinates": [{type: Number, required: false}]
                     },
     }
###  [Service]
     {
      "Service": {"type":[ "service1", "Service2", "Service3" ]  , required: true},
     }
###  [ServiceAvailability]
     {
      "ServAvail": {"type":[ "service1", "Service2", "Service3" ]  , required: true},
      "ServNotAvail": {"type":[ "service1", "Service2", "Service3" ]  , required: true},
      "ServCancel": {"type":[ "service1", "Service2", "Service3" ] },
     }
 ###  [Reservation]
     {
      "ReservAvail": {"type":[ "service1", "Service2", "Service3" ]  , required: true},
      "ReservNotAvail": {"type":[ "service1", "Service2", "Service3" ]  , required: },
      "ReservTime": {"type":[ "service1", "Service2", "Service3" ]  , required: },
      "ReservDate": {"type":[ "service1", "Service2", "Service3" ]  , required: },
      "ReservLoc": {"type":[ "service1", "Service2", "Service3" ]  , required: },
     }
###  [Alert]
    This part contains 2 section
     1.  Alert Sent by (User/Employee/Operator)
     2.  Alert Received by (User/Employee/Operator)

     {
    "UserAlertS" [(_id) enum("Service" ,"Reservation", "Canceled ", "Claim", "Rate", "Help")]
    "EmpAlertS"[(_id) enum("Moving", "Arrived", "Engaged", "Canceled", "Finished","Delayed","Help"])
    "OperAlertS"[(_id) enum("Service", "Reservation", "Moving", "Arrived", "Engaged", "Canceled", "Finished","Delayed","claim","PromCode","PayBack"])
    "UserAlertR"[(_id) enum("Moving", "Arrived", "Engaged", "Canceled", "Finished","Delayed","Help"])
    "EmpAlertR"[(_id) enum("Service", "Reservation", "Canceled", "Help"])
    "OperAlertR"[(_id) enum("Service", "Reservation", "Moving", "Arrived", "Engaged", "Canceled", "Finished","Delayed","Help","Claim",])

     "content" (string, media),
     "content-type" (enum["text", "media"]),

     }
###  [Ranking]
     {
      "UserRanking": {type: number, required: true},
      "EmpRanking": {type: number, required: true},
     }
###  [Invitation]
     {
      "Invitation": {type: string},
     }
###  [PromoCode (embedded)]
     {
       "PromoCode": {type: string},
     }
###  [Claim]
     {
    "UserClaim" : [(_id) the id of the users who participate in the claim],
    "EmpClaim" : [(_id) the id of the employee who participate in the claim],
     Description: {type: String, required: false},
     AvatarId: {type: String, required: true},
     "owner": {
              kind: (enum["Operator"]),
              item: (_id) the id of the owner
              },
    "Message" ([_id]) This is a stack where the new messages are added on top.,
     }

###  [Employee]
     {
      In this part Employee has his/her space

      "Name" :(string),
      "PhoneNumbers" : ([_id]),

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
      In this part Operator have full access to the program, can control and manage all users and Employees.
     
     }
###  [Assets]
     {
      "type": (enum["image" , "video", "audio"]),
      "addressId" (_id),
      "owner": {
                kind: (enum["user", "operator"]),
                item: (_id) the id of the owner
               }
