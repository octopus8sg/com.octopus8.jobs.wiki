```JS
db.opportunities.aggregate([
//1 stage select
    {$match:
        {"postedFor": "5dabb38e96725b002bfffb57",
        "type":"JOBS",
//        "functions":/,/,
        }
    },
//to use this lookup first extract employers using import employers query with $out step uncommented
    {$lookup: {
                from: "employers",
                localField: "postedBy",
                foreignField: "external_id",
                as: "employer_from"
            }
            },
    {
        $match: {
            "employer_from": {$ne: []}
        }
    },
    {$project: {
        "employer_from": 1,
        "code": 1,
        "employer": "$postedFor", //employer
        "title": "$name",
        "location": 1, //lookup array
        "status": 1,
        "contact": "$postedBy", //employer
        "description": 1,
        "type": 1,
        "skills": "$functions", //lookup array
        "vacancies": 1,
        "currency": "$salary.currencyType",
        "amount": "$salary.amount",
        "role": "$jobType", //lookup array ROLE
        "posted_on": "$createdDate",
        "Educational Qualifications  WPLN": "$metadata.Educational Qualifications  WPLN",
        "Salary Details": "$metadata.Salary Details",
        "ESS":"$metadata.ESS",
        "JED":"$metadata.Job Expired Date",
        "Type of Employment":"$metadata.Type of Employment",
        "Employment": "$metadata.Employment",
        "Contract Duration": "$metadata.Contract Duration ",
        "Address of Workplace if different from above": "$metadata.Address of Workplace if different from above",
        "Work on Weekend and Public Holiday": "$metadata.Work on Weekend and Public Holiday",
        "Type of Work Week": "$metadata.Type of Work Week",
        "Shift Work Required": "$metadata.Shift Work Required ",
        "Working Hours": "$metadata.Working Hours",
        "Overtime Pay": "$metadata.Overtime Pay",
        "Type of Disabilities preferred": "$metadata.Type of Disabilities preferred  ",
        "Is there any canteen or food centre nearby": "$metadata.Is there any canteen or food centre nearby",
        "Transport Provided": "$metadata.Transport Provided",
        "Remarks": "$metadata.Remarks"
    }
    },
    //2 stage trim and remove " ,"
    {$project: {
    "employer_from": 1,
        "code": 1,
        "employer": 1, //employer
        "title": {$trim: {input: { $replaceAll:
            { input: "$title",
            find: " ,",
            replacement: "," } } } },
        "location": {$trim: {input: { $replaceAll:
            { input: "$location",
            find: " ,",
            replacement: "," } } } }, //lookup array
        "status": 1,
        "contact": 1, //employer
        "description": {$trim: {input: { $replaceAll:
            { input: "$description",
            find: " ,",
            replacement: "," } } } },
        "type": 1,
        "skills": {$trim: {input: { $replaceAll:
            { input: { $replaceAll:
            { input: "$skills",
            find: " ,",
            replacement: "," } },
            find: ",",
            replacement: "|" } } } }, //lookup array
        "vacancies": 1,
        "currency": 1,
        "amount": 1,
        "role": {$trim: {input: { $replaceAll:
        { input: { $replaceAll:
        { input: "$role",
        find: " ,",
        replacement: "," } },
            find: ",",
            replacement: "|" } } } }, //lookup array ROLE
        "posted_on": 1,
        "Educational Qualifications  WPLN": 1,
        "Salary Details": 1,
        "ESS":1,
        "Type of Employment":1,
        "Employment": 1,
        "Contract Duration": 1,
        day: { $substr: [ "$JED", 0, 2 ] },
        month: { $substr: [ "$JED", 3, 2 ] },
        year: { $substr: [ "$JED", 6, 4 ] },
//        "Job Expired Date":1,
        "Address of Workplace if different from above": 1,
        "Work on Weekend and Public Holiday": 1,
        "Type of Work Week": 1,
        "Shift Work Required": 1,
        "Working Hours": 1,
        "Overtime Pay": 1,
        "Type of Disabilities preferred": 1,
        "Is there any canteen or food centre nearby": 1,
        "Transport Provided": 1,
        "Remarks": 1
    }
    },
    //3 stage rename
    {$project: {
//    "employer_from": 1,
        "external_id": {$toString:"$_id"},
        "_id":0,
        "CODE": "$code",
//        "EMPLOYER": "$employer", //employer
        "TITLE": "$title",
        "LOCATION": "$location", //lookup array
//        "STATUS": "$status",
        "CONTACT": "$contact", //employer
        "DESCRIPTION": "$description",
        "TYPE": "$type",
        "SKILLS": "$skills", //lookup array
        "VACANCIES": "$vacancies",
        "CURRENCY": "$currency",
        "AMOUNT": "$amount",
        "ROLE": "$role", //lookup array ROLE
        "POSTED_ON:": "$posted_on",
        "Educational Qualifications  WPLN": 1,
        "Salary Details": 1,
        "ESS":1,
        "Type of Employment":1,
        "Employment": 1,
        "Job Expired Date":{ $replaceAll:
            { input: {$concat: [ "$year", "-", "$month", "-","$day" ]},
            find: "--",
            replacement: "" } },
        "Expired Date":{ $replaceAll:
            { input: {$concat: [ "$year", "-", "$month", "-","$day" ]},
            find: "--",
            replacement: "" } },
        "Contract Duration": 1,
        "Address of Workplace if different from above": 1,
        "Work on Weekend and Public Holiday": 1,
        "Type of Work Week": 1,
        "Shift Work Required": 1,
        "Working Hours": 1,
        "Overtime Pay": 1,
        "Type of Disabilities preferred": 1,
        "Is there any canteen or food centre nearby": 1,
        "Transport Provided": 1,
        "Remarks": 1
    }
    },
//    {$limit: 2}
   ])
```