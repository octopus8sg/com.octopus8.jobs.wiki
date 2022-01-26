```JS
db.organisation.aggregate([
//stage 1
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57"}
    },
    {$project: { "id": { "$toString": "$_id" } }},
    {$out:"employers"}
    ])
```