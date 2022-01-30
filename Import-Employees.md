```JS
db.member.aggregate([
//stage 1
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57",
        "studentType":"STUDENT"
        }
    },
//stage 2
//needed fields, rowwebsite
    {$project: {
    sNumber: 1, //external_id
    //name
    firstName: {$trim: {input: "$firstName"}},
    lastName: {$trim: {input: "$lastName"}},
    middleName: {$trim: {input: "$middleName"}},
    gender : 1, // gender
    dob : 1, //dob
    program : 1, //program
    phone: "$mobileNo", //phone
    emailId:1,
    organisationId : 1, //school
    address: 1, //address
    metadata: 1, //custom_fields
               }
               },
////stage 3
////website, email
    {$project: {
    external_id: "$_id",
    CODE: "$sNumber",
    SCHOOL: "$organisationId",
    firstName: 1,
    lastName: 1,
    middleName: 1,
    dob:1,
    gender:1,
    phone:1,
    email: { //email
                 $cond: [ { $regexMatch: {
                 input: "$emailId",
                 regex: /^[^\s@]+@[^\s@]+\.[^\s@]+[^\s\.]$/i}
                  }, "$emailId", "" ]
               },
    address: 1,
    metadata: 1, //custom_fields
               }
               },
// stage 4
// unwind address
    {$project: {
    external_id: 1,
    CODE: 1,
    SCHOOL: 1,
    firstName: 1,
    lastName: 1,
    middleName: 1,
    day: { $substr: [ "$dob", 0, 2 ] },
    month: { $substr: [ "$dob", 3, 2 ] },
    year: { $substr: [ "$dob", 6, 4 ] },
    gender:1,
    program : 1, //program
    phone:1,
    email: 1,
    metadata: 1, //custom_fields
    RESIDENTIAL: {
            $filter: {
               input: "$address",
               as: "addr",
               cond: { $eq: [ "$$addr.addressType", "RESIDENTIAL" ] }
            }
         },
    PERMANENT: {
            $filter: {
               input: "$address",
               as: "addr",
               cond: { $eq: [ "$$addr.addressType", "PERMANENT" ] }
            }
         },
    } },
    {$unwind: {path: "$PERMANENT", preserveNullAndEmptyArrays: true}},
    {$unwind: {path: "$RESIDENTIAL", preserveNullAndEmptyArrays: true}},
// stage 5
// address fields
    {$project: {
    external_id: 1,
    CODE: 1,
    firstName: 1,
    lastName: 1,
    middleName: 1,
    EMAIL: {$trim: {input: "$email"}},
    PHONE:{$trim: {input: "$phone"}},
    SCHOOL: 1,
    GENDER: {$trim: {input: "$gender"}},
    DOB:{ $concat: [ "$year", "-", "$month", "-","$day" ] },
    PROGRAM:{$trim: {input: "$program"}},
    RESIDENTIAL_CITY: "$RESIDENTIAL.city",
    RESIDENTIAL_COUNTRY: "$RESIDENTIAL.country",
    RESIDENTIAL_ADDRESS_LINE: "$RESIDENTIAL.line1",
    RESIDENTIAL_ADDRESS_LINE_2: "$RESIDENTIAL.line2",
    RESIDENTIAL_POSTAL_CODE: "$RESIDENTIAL.pincode",
    PERMANENT_CITY: "$PERMANENT.city",
    PERMANENT_COUNTRY: "$PERMANENT.country",
    PERMANENT_ADDRESS_LINE: "$PERMANENT.line1",
    PERMANENT_ADDRESS_LINE_2: "$PERMANENT.line2",
    PERMANENT_POSTAL_CODE: "$PERMANENT.pincode",
    "ESS Secondary" : {$trim: {input: "$metadata.ESS Secondary"}},
    "Client Status" : {$trim: {input: "$metadata.Client Status"}},
    "Education" : {$trim: {input: { $replaceAll:
            { input: "$metadata.Education ",
            find: " '",
            replacement: "'" } } } },
    "Education others" : {$trim: {input: "$metadata.Education others"}},
    "Main Disability" : {$trim: {input: "$metadata.Main Disability "}},
    "Secondary Disability" : {$trim: {input: "$metadata.Secondary Disability"}},
    "Client Specialization 1" : {$trim: {input: "$metadata.Client Specialization 1 "}},
    "Job title 1" : {$trim: {input: "$metadata.Job title 1"}},
    "Client Specialization 2" : {$trim: {input: "$metadata.Client Specialization 2"}},
    "Job title 2" : {$trim: {input: "$metadata.Job title 2"}},
    "Client Specialization 3" : {$trim: {input: "$metadata.Client Specialization 3"}},
    "Job title 3" : {$trim: {input: "$metadata.Job title 3"}},
    "Specialization Others" : {$trim: {input: "$metadata.Specialization Others"}},
    "Job Location Preferred" : {$trim: {input: "$metadata.Job Location Preferred"}},
    "Work on Weekend and Public Holiday" : {$trim: {input: "$metadata.Work on Weekend and Public Holiday"}},
    "Ok with Shift Work" : {$trim: {input: "$metadata.Ok with Shift Work "}},
    "Additional Information" : {$trim: {input: "$metadata.Additional Information "}},
    }
    },
//    {$out: "employees"}
    ])
```