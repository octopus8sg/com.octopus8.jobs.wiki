```JS
db.organisation.aggregate([
//stage 1
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57"}
    },
//stage 2
//needed fields, rowwebsite
    {$project: {
    organisationCode: 1,
    organisationName: 1,
    industry: {$trim: {input: "$industry"}},
    email: "$organisationEmailId",
    phone: "$organisationPhoneNo",
    orgType: "$type",
    address: 1,
    metadata: 1,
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
    metadata: 1,
    rawemail: {
                 $cond: [ { $regexMatch: {
                 input: "$email",
                 regex: /^[^\s@]+@[^\s@]+\.[^\s@]+[^\s\.]$/i}
                  }, "$email", "" ]
               },
    phone:1,
    orgType: 1,
//    industry: {
//                 $cond: [ { $regexMatch: {
//                 input: "$industry",
//                 regex: /Retail, Sales & Marketing/i}
//                  }, "RSM", "$industry" ]
//               },
    industry: 1,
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
    industry: 1,
    metadata: 1,
    city: "$address.city",
    state: "",
//there is no such province/state like SG in CiviCRM
    country: "$address.country",
    addresline1: "$address.line1",
    addresline2: "$address.line2",
    pincode: "$address.pincode",
    }
    },
//stage 6
//all fields to their place
    {$project: {
//    "_id": 0,
    "external_id": {$toString: "$_id"},
    CODE:{$trim: {input: "$organisationCode"}},
    NAME:{$trim: {input: "$organisationName"}},
    EMAIL:{$trim: {input: "$rawemail"}},
    PHONE:{$trim: {input: "$phone"}},
    TYPE: {$trim: {input:"$orgType"}},
    WEBSITE: {$trim: {input: "$website"}},
    INDUSTRY: {$trim: {input: "$industry"}},
    ADDRESS_LINE_1: {$trim: {input: "$addresline1"}},
    ADDRESS_LINE_2: {$trim: {input: "$addresline2"}},
    CITY: {$trim: {input: "$city"}},
    STATE: {$trim: {input: "$state"}},
    COUNTRY: {$trim: {input: "$country"}},
    POSTAL_CODE: {$trim: {input: "$pincode"}},
    "Employer Industry": {$trim: {input: "$metadata.Employer Industry"}},
    "ESS" : {$trim: {input: "$metadata.ESS"}},
    "ESS Secondary" : {$trim: {input: "$metadata.ESS Secondary"}},
    "SGE liaison person in charge" : {$trim: {input: "$metadata.SGE liaison person in charge"}},
    "Is the place accessible?" : {$trim: {input: "$metadata.Is the place accessible?"}},
    "Is the building wheelchair friendly and accessible?" : {$trim: {input: "$metadata.Is the building wheelchair friendly and accessible?"}},
    "Does the building have handicap toilets?" : {$trim: {input: "$metadata.Does the building have handicap toilets?"}}
    }
    },
//    {$out: "employers"}
    ])
```