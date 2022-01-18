```JS
db.organisation.aggregate([
//stage 1
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57",
        "organisationType":"EMPLOYER"}
    },
//stage 2
//needed fields, rowwebsite
    {$project: {
    organisationCode: 1,
    organisationName: 1,
    email: "$organisationEmailId",
    phone: "$organisationPhoneNo",
    orgType: "$type",
    address: 1,
    rawwebsite: {
                 $cond: [ { $regexMatch: {
                 input: "$organisationUrl",
                 regex: /(http|ftp|https):\/\/[\w-]+(\.[\w-]+)+([\w.,@?^=%&amp;:\/~+#-]*[\w@?^=%&amp;\/~+#-])?/i}
                  }, "$organisationUrl", { $concat: [ "https://", "$organisationUrl"] } ]
               }
               }
               },
//stage 3
//website, email
    {$project: {
    organisationCode: 1,
    organisationName: 1,
    rawemail: {
                 $cond: [ { $regexMatch: {
                 input: "$email",
                 regex: /^[^\s@]+@[^\s@]+\.[^\s@]+$/i}
                  }, "$email", "" ]
               },
    phone:1,
    orgType: 1,
    address: 1,
    website: {
                 $cond: [ { $regexMatch: {
                 input: "$rawwebsite",
                 regex: /(http|ftp|https):\/\/[\w-]+(\.[\w-]+)+([\w.,@?^=%&amp;:\/~+#-]*[\w@?^=%&amp;\/~+#-])?/i}
                  }, "$rawwebsite", "" ]
               }
               }
               },
//stage 4
//unwind address
    {$unwind: {path: "$address", preserveNullAndEmptyArrays: true}},
//stage 5
//address fields
    {$project: {
    organisationCode: 1,
    organisationName: 1,
    rawemail:1,
    phone:1,
    orgType:1,
    website:1,
    city: "$address.city",
    addresline1: "$address.line1",
    addresline2: "$address.line2"
    }
    },
//stage 6
//all fields to their place
    {$project: {
    CODE:"$organisationCode",
    NAME:"$organisationName",
    EMAIL:"$rawemail",
    PHONE:"$phone",
    TYPE: "$orgType",
    WEBSITE: "$website",
    ADDRESS_LINE_1: "$addresline1",
    ADDRESS_LINE_2: "$addresline2",
    CITY: "$city"
    }
    },
    ])
```