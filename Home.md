## Logged Routes
### Articles (/articles)
 - GET (*/all/{page}/{rpp}*) - Fetch all articles on database in paginated list including hidden ones.
 - POST (/) - Create new article
 - GROUP (/{article_id})
	 - PUT (/) - Update Article
	 - DELETE (/) - Delete Article
	 - GROUP (/comments)
		 - POST (/) - Create Comment
		 - PUT (/) - Update Comment
		 - DELETE (/) - Delete Comment
### GuestBook (/guestbook)
- POST (/) - Create guestbook entry
- PUT (/) - Update guestbook entry
- DELETE (/) - Delete guestbook entry
### Shop Payments (/payments)
- GET (*/all/{page}/{rpp}*) - Get all payments in paginated list
- POST (/) - Create payment
- GROUP (/{payment_id})
	- GET (/) - Get payment information by payment id
	- PUT (/) - Update payment 
### Photos (/photos/{photo_id})
- GET (/) - Get photo by photo id
- PUT (/) - Update photo like for example set as hidden
### Ranks (/ranks)
- GET (*/all/{page}/{rpp}*) - Get all ranks in paginated list
- GET (/) - Get all ranks in list
- GET (*/columns*) - Get all permissions table columns
- POST (/) - Create rank
- GROUP (*/{rank_id}*)
	- GET (/) - Get rank by rank id
	- PUT (/) - Update rank
### Roles (/roles)
- GET (*/all/{page}/{rpp}*) - Get all Roles in paginated list including hidden roles
- GET (*/available/{page}/{rpp}*) - Get available roles in paginated list
- POST (/) - Create role
- GROUP (/{role_id})
	- GET (/) - Get Role by role id
	- PUT (/) - Update Role
	- PUT (*/toggle-permission/{role_permission_id}*) - Toggle a single role permission by permission Id
	- PUT (*/clear-permissions*) - Clear all role permissions
	- GROUP (/role-rank)
		- POST (/) - Create relation between role and rank
		- PUT (/) - Update relation between role and rank
		- DELETE (/) - Remove relation between role and rank
- GROUP (*/role-hierarchy*)
	- GET (*/role-tree*) - Get all roles in role tree mode including hidden ones
	- GET (*/available-tree*) - Get only available roles in role tree mode
	- POST (/) - Create a relation between parent role and child role
	- PUT (/) - Update a relation between parent role and child role
	- DELETE (/) - Delete a relation between parent role and child role
- GROUP (*/role-permissions*)
	- GET (*/all/{page}/{rpp}*) - Get all role permissions in paginated list
	- GET (/) - Get all role permissions in list
	- POST (/) - Create a role permission
	- GROUP (/{role_permission_id})
		- PUT (/) - Update a role permission
		- DELETE (/) - Delete a role permission
## Shop Offers (/shop)
- GET (*/all/{page}/{rpp}*) - Get all shop offers in paginated list including hidden ones
- GET (*/available/{page}/{rpp}*) - Get only available shop offers in paginated list
- POST (/) - Create a shop offer
- GROUP (/{offer_id}) -
	- GET (/) - Get shop offer by offer id
	- GET (*/payments*) - Get all purchases for that offer
	- PUT (/) - Update offer
	- DELETE (/) - Delete Offer
## Authenticated User (/user)
- GET (/) - Get logged user information
- GET (*/ticket*) - Get SSO Ticket
- GET (*/permissions*) - Get logged user permissions 
- GET (*/badges/slots*) - Get logged user badges on current badge slots
- GET (*/votes-history*) - Get all votes activity
- GET (*/friends/{page}/{rpp}*) - Get logged user friends in paginated list
- GROUP (*/change*)
	- PUT (*/general-settings*) - Update general settings
	- PUT (*/password*) - Update password
	- PUT (*/email*) - Update email
## Users (/users)
- GET (*/all/{page}/{rpp}*) - Get all users in paginated list
- GROUP (*/{user_id}*)
	- GET (/) - Get user information
	- GET (*/payments*) - Get user all payments history
	- GET (*/votes-history*) - Get user vote activity
	- GROUP (*/update*)
		- PUT (*/rank*) - Update rank
		- PUT (*/username*) - Update username
		- PUT (*/reset-password*) - Reset password
	- GROUP (*/currency*)
		- Nothing yet...
### RCON (/rcon)
- POST (*/execute*) - Executes rcon command
### Server (/server)
- GROUP (*/nitro-texts*)
	- GET (/) - Get nitro texts
	- PUT (/) - Update nitro texts
- GROUP (*/badges*)
	- GET (*/exists/{badge_code}*) - Returns boolean whether the badge exists or not
	- POST (*/upload*) - Uploads badge and updates nitro-texts
### Logout (/logout)
- POST - Logs out user
## No Logged Routes
### Login (/login)
- POST (/) - Logs in user
### Register (/register)
- POST (/) - Registers user
- GET (*/looks*) - Get available registration looks
### Articles (/articles)
 - GET (*/available/{page}/{rpp}*) - Fetch only available articles in paginated list
 - GET (*/pinned/{page}/{rpp}*) - Fetch available pinned articles in paginated list 
 - GROUP (*/{article_id}*)
	 - GET (/) - Get article by article id
	 - GET (/comments/{page}/{rpp}) - Get article comments 
### Guilds (/guilds)
 - GET (*/all/{page}/{rpp}*) - Fetch all hotel guilds in paginated list 
 - GET (*/top/members/{top}*) - Get top X guilds with most members 
 - GROUP (*/{guild_id}*)
	 - GET (/) - Get guild by guild id
	 - GET (/members/{page}/{rpp}) - Get guild members in paginated list 
	 - GET (/guestbook/{page}/{rpp}) - Get guild guestbook in paginated list
### Rooms (/rooms)
 - GET (*/all/{page}/{rpp}*) - Fetch all hotel rooms in paginated list 
 - GET (*/top/visited/{top}*) - Get top X rooms with most current users in
 - GROUP (*/{room_id}*)
	 - GET (/) - Get room by room id
### Profiles (/profile/{username})
- GET (*/*) - Get user profile info
- GET (*/badges/slots*) - Get user profile badge slots
- GET (*/badges/{page}/{rpp}*) - Get all user profile badges in paginated list
- GET (*/friends/{page}/{rpp}*) - Get all user profile friends in paginated list
- GET (*/guilds/{page}/{rpp}*) - Get all user profile guilds in paginated list
- GET (*/rooms/{page}/{rpp}*) - Get all user profile rooms in paginated list
- GET (*/photos/{page}/{rpp}*) - Get all user profile photos in paginated list
- GET (*/guestbook/{page}/{rpp}*) - Get all user guestbook entries in paginated list