
>  Company
`
{
   "name" (string),</br>
   "owner": {
       kind: (enum["user", "community"]),
       item: (_id) the id of the owner
   },
   "branch" (string),
   "type" (enum["es", "ar"]),
   "representatives" : ([person])
   "addresses" : ([_id]) ,
   "phoneNumbers" : ([_id])
}
`