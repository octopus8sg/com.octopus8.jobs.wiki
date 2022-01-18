db.organisation.aggregate([
//stage 1 - only needed institution
    {$match:
        {"instituteId": "5dabb38e96725b002bfffb57"}
    },
//stage 2 - convert everything to UrlLikeness, if it is not Url - that is, add https:// to the start
    {$project: {rowwebsite: {
                 $cond: [ { $regexMatch: {
                 input: "$organisationUrl",
                 regex: /(http|ftp|https):\/\/[\w-]+(\.[\w-]+)+([\w.,@?^=%&amp;:\/~+#-]*[\w@?^=%&amp;\/~+#-])?/}
                  }, "$organisationUrl", { $concat: [ "https://", "$organisationUrl"] } ]
               }}},
//stage 3 - remove everything that is not url
    {$project: {website: {
                 $cond: [ { $regexMatch: {
                 input: "$rowwebsite",
                 regex: /(http|ftp|https):\/\/[\w-]+(\.[\w-]+)+([\w.,@?^=%&amp;:\/~+#-]*[\w@?^=%&amp;\/~+#-])?/}
                  }, "$rowwebsite", "" ]
               }}}
    ])