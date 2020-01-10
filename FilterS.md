# Overview 

**FilterS** is a pseudo-subsystem of **CGRateS** made of code blocks applied to generic events (hashmaps) to allow/deny further processing.

A _Tenant_ will define multiple Filter profiles via .csv or API calls. The Filter profile ID is unique within a tenant but it can be repeated over multiple _Tenants_.

To be used in event processing, a _FilterProfile_ will be attached inside another subsystem profile definition, otherwise Filter profile will have no effect on its own. 

A subsystem can use a _Filter_ via _FilterProfile_ or in-line (ad-hock in the same place where the subsystem profile is defined).

# Parameters

## FilterProfile 

A Filter profile can be shared between multiple subsystem profile definitions.

A Filter profile can contain any number of Filter rules and each of them must pass for the filter profile to pass.

A Filter profile can be activated on a specific interval if multiple filters are used within a subsystem profile at least one needs to be active and passing for the subsystem profile to pass the event.

* _Tenant_: is the tenant on the platform (one can see the tenant as partition ID)
* _ID_: the identifier for the _AttributeProfile_, unique within a _Tenant_
* _ActivationInterval_: is the time interval when this profile becomes active. If undefined, the profile is always active. Other options are start time, end time or both.
* _Rules_: list of rules which this filter must match. There is an _AND_ logical operation between them.


## FilterRule

* _Type_: the matching logic of each FilterRule is given by its type. The following types are implemented:
  * _*string_ will match in full the *FieldName* with at least one value defined inside *Values*. Any of the values matching will have the FilterRule as *matched*. 
  * _*notstring_ is the negation of *\*string*.
  * _*prefix_ will match at beginning of *FieldName* one of the values defined inside *Values*.
  * _*notprefix_ is the negation of *\*prefix*.
  * _*suffix_ will match at end of *FieldName* one of the values defined inside *Values*.
  * _*notsuffix_ is the negation of *\*suffix*.
  * _*empty_ will make sure that *FieldName* is empty or it does not exist in the event.
  * _*notempty_ is the negation of *\*empty*.
  * _*exists_ will make sure that *FieldName* exists in the event.
  * _*notexists_ is the negation of *\*exists*.
  * _*timings_ will compare the time contained in *FieldName* with one of the TimingIDs defined in Values.
  * _*nottimings_ is the negation of *\*timings*.
  * _*destinations_ will make sure that the *FieldName* is a prefix contained inside one of the destination IDs as *Values*.
  * _*notdestinations_ is the negation of *\*destinations*.
  * _*rsr_ will match the *RSRRules* defined in Values.
  * _*notrsr_ is the negation of *\*rsr*.
  * _*lt_ (less than), *\*lte* (less than or equal), *\*gt* (greater than), *\*gte* (greater than or equal) are comparison operators and they pass if at least one of the values defined in *Values* are passing for the *FieldName* of event. The operators can compare string, float, int, time.Time, time.Duration, however both types need to be the same, otherwise the filter will raise *incomparable* as an error.

* _FieldName_: the field name in the event which is compared.
* _Values_: a list of values that the _FieldName_ can have. Between the _Values_ there is a logical _OR_ applied.


## InlineFilter 

To facilitate quick filter definition (without the need of separate _FilterProfile_), one can define filters directly as _FilterIDs_ following the special format.

Inline filter format:
 `filterType:fieldName:fieldValue`

Example:: 
 `*string:WebsiteName:CGRateS.org`


# Subsystem profiles selection based on FilterS

When a subsystem will process an event it will need to find fast enough (close to real-time and most preferably with constant speed) all the profiles having filters matching the event. For a low number of profiles (tens of) we can go through all available profiles and check their filters but as soon as the number of profiles is growing, the processing time will exponentially grow also. As an example, the [AttributeS](AttributeS) need to deal with 20 mil+ profiles for several portability implementations.

To guarantee constant processing time - **O(1)** - **CGRateS** will use internally a profile selection mechanism based on indexed filters which can be enabled within *.json* configuration file via *indexed_selects*. When *indexed_selects* is disabled, the indexes will not be used at all and profiles will be checked one by one. On the other hand, if *indexed_selects* is enabled, each FilterProfile needs to have at least one *\*string* or *\*prefix* type to be visible to the indexes (otherwise being completely ignored).

Following settings are further applied once *indexed_selects* is enabled:

* _string_indexed_fields_: list of field names in the event which will be checked against string indexes (defaults to nil which means check all fields)
* _prefix_indexed_fields_: list of field names in the event which will be checked against prefix indexes (default is empty, hence prefix matching is disabled inside indexes - small optimization since for prefixes there are multiple queries done for one field)
* _nested_fields_: this is used if _string_indexed_fields_ or _prefix_indexed_fields_ are not specified. If this is true will check all fields in the event else will only check the fields on the first level of the event. 

 
