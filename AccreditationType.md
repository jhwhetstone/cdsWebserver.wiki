# AccreditationType
## org.pesc.core.coremain

Accreditation Organization: This will be used to house the Accrediting Body and the Accrediting Body Name if the Accrediting Body Acronym is not known, represented by "Other"

* `AccreditationType`

 * `AccreditationTypeType AccreditingBodyCode (Enum.<Accrediting Body Code>)`

    Acronym Enumerated List of values of the different Accrediting Bodies including "Other" for not known
***
 * `String AccreditingBodyName (min=1, max=80)`

    If AccreditingBody Acronym is Other, use this optional text field (max length = 80) to enter the Accrediting Body Name.
***
 * `List<String> NoteMessage`
