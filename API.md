_domain_ denotes the root location of the server. It defaults to localhost:5000.

_domain/api/v1_ is the path for the initial version of the REST API. This path does not currently accept requests - ideally this would be an endpoint accepting GET requests, returning URIs and possibly more meta info for all of the existing endpoints.

All returned data is JSON formatted. All references to a 'db' are in quotes as the 'db tables' are just json files.

***

#### Implemented endpoints

`/proposals`

- GET: A list of all proposals in the registry. Each returned proposal currently includes all of it's fields. Should this (optionally?) just return a URI? Don't want a lot of hits to individual proposals, but an option to only get back (very) minimal data might also be useful.
  - Query strings: append as `/proposals?keyword1=value1&keyword2=value2,value3,value4&...` where keywords are:
    - `select`: with possible values `request`, `allocation`, `fap`, `contacts`, and `core`/`none`/an empty string (these are synonyms). By default, with no select values given, *all* of the data attached to a proposal will be returned. If any `select` values are specified, only the core proposal data and related data from those 'subsections' will be returned ie. proposal-spreadsheets might use `$select=fap,request` to get only the core data, 'panel', 'score', 'feedback', 'requested_time', 'requested_instrument', and 'alternative_instruments' attributes for the returned proposals, ignoring the unneeded allocation and contact attributes. **Alternative** - by default, give only core attributes, select values are used only to add more attributes.
    - `$<attribute>`: filters returned proposals to those matching the given attribute ie. with `$facility=isis`, only isis experiments are returned, with `$access_route=Direct Access,Xpress` only 'Direct access' and 'Xpress' proposals are returned, etc.

 - POST: Accepts JSON objects. If all of the required data is included (all core data except `notes`), creates a new entry in the 'db' with the next available `id` and sets `created` as the current datetime. If additional attributes are provided, creates linked entries in the other 'tables'

`/proposals/<proposal_id>`

 - GET: Retrieves a single proposal. All of the query strings valid on the collection are also usable here, though being able to use `$<attribute>` filters seems silly. This is the endpoint which URIs attached to returned proposals point at. **Alternative** - use reference number instead of id from 'db'. Currently not possible as reference number is not guaranteed to be unique, but maybe if the registry was in charge of handing out reference numbers? Would still need to handle legacy. Also, longer URIs.

***

#### Planned/possible endpoints

`/proposals/<proposal_id>`
 - PUT/PATCH: Overwrite/update the given proposal

`/funding` and `/funding/<funding_id>`
  - These are likely to be complex objects in their own right, and largely have distinct use cases from the general 'proposal' data, so may make sense to have them at a separate endpoint rather than embedding them directly into proposals. Proposals would include links to their related funding objects, and vice versa.

`/contacts` and `/contacts/<contact_id>`
  - Worth having a separate endpoint? Would probably still include the `contact` subsection for proposals, but could additionally go the other way round and give a way to get contacts, which have (links to) all the proposals they are attached to.

***

_Note_ - This took the approach of a 'stupid' api, that accepts already generalised and validated 'proposals', rather than trying to transform data from various formats from different producers (ie. individual facility front ends). This was necessary here to be done quickly, but I think the approach is likely to be better for the final system as well. What makes a proposal 'valid' for a facility is complicated - the front ends define what 'valid' means, and it takes a whole application to fill that role, so it is very likely to be too complex to include in the registry.