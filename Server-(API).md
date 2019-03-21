We have a server-side application running which connects to the database. We access the database through a RESTful API. 

## API Endpoints

Users:
- `user/<uid>` GET, PUT, POST, ~DELETE~
   - restrict PUT, only POST once, don't allow DELETE
- `user/<uid>/usergroups` GET 
   - filter by *member, owner, invited, requested*
- `user/<uid>/usergroups/<ugid>` GET, PUT, DELETE, POST
- `user/<uid>/events` GET 
   - filter by *confirmed, requested, invited, organizing*
- `user/<uid>/events/<eid>` GET, PUT, POST, DELETE

User groups:
- `usergroup/<ugid>` GET, PUT, POST, DELETE
   - restrict PUT and DELETE
- `usergroup/<ugid>/members` GET
- `usergroup/<ugid>/members/<uid>` GET, POST, DELETE
- `usergroup/<ugid>/owners` GET
- `usergroup/<ugid>/owners/<uid>` GET, POST, DELETE
- `usergroup/<ugid>/invited` GET
- `usergroup/<ugid>/invited/<uid>` GET, POST, DELETE

ProductCategory:
- `prodcat/get` get all product categories

EventCateogory:
- `evcat/get` get all event categories

Location:
- `location/get` get all locations

Event: 
- `events` GET
   - filter by category, location, time

to be continued