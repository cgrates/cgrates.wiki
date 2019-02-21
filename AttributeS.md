# Overview

**AttributeS** is a standalone subsystem within **CGRateS** and it is the equivalent of a key-value store.

As most of the other subsystems, it is performance oriented, stored inside _DataDB_ but cached inside the _cgr-engine_ process. 
Caching can be done dynamically/on-demand or at start-time/precached and it is configurable within "cache" section in the .json configuration file.

# Selection

It is able to process generic events (hashmaps) and decision for matching it is outsourced to [FilterS](FilterS)

If there are multiple profiles (configurations) matching, the one with highest _Weight_ will be the winner. There can be only one _AttributeProfile_ processing the event per _process run_. If one configures multiple _process runs_ either in _.json_ configuration file or as parameter to the _.ProcessEvent_ API call, the output event from one _process run_ will be forwarded as input to the next selected profile. There will be independent _AttributeProfile_ selection performed for each run, hence the event fields modified in one run can be applied as filters to the next _process run_, giving out the possibility to chain _AttributeProfiles_ and have multiple replacements with a minimum of performance penalty (in-memory matching).


# Parameters

## AttributeProfile

* _Tenant_: is the tenant on the platform (one can see the tenant as partition ID)
* _ID_: identifier for the _AttributeProfile_, unique within a _Tenant_
* _Context_: a list of _contexts_ applying to this profile. A _context_ is usually associated with a logical phase during event processing (ie: _*sessions_ or _*cdrs_ for events parsed by [SessionS](SessionS) or [CDRs](CDRs))
* _FilterIDs_: list of _FilterProfiles_ which should match in order to consider the _AttributeProfile_ matching the event.
* _ActivationInterval_: is the time interval when this profile becomes active. If undefined, the profile is always active. Other options are start time, end time or both.
* _Blocker_: in case of multiple _process runs_ are allowed, this flag will break further processing.
* _Weight_: used in case of multiple profiles matching an event. The higher, the better (0 has lowest possible priority).
* _Attributes_: list of attribute objects part of this profile
