```JS
db.organisation.aggregate([
//1 stage select
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57",
        "organisationType":"EMPLOYER"}
    },
//2 stage trim ess
{ $project : { ess : { $trim: {input: "$metadata.ESS"} }} },
//3 stage group ess
{ $group : { _id: "$ess" } },
   ])
```