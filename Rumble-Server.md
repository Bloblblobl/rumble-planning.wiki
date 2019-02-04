## Rumble Server 1.0

## Rumble Server 2.0 Roadmap
* Port networking from REST API to gRPC API
* Add roles and permissions for the following actions:
  * Create, delete, rename room
  * Kick/ban/unban users from room/server
  * Invite users to room
  * Grant/revoke role membership/permissions
  * Send/read messages
* Microservice architecture (single repo)
  * Add authorization microservice for permissions
  * Add user service to handle register, login, logout, etc.
    * Add Industry-standard authorization (OAuth)
    * Add avatars

TODO: Make page for terminology (Kick, invite, etc.)

For Client https://github.com/grpc/grpc-web

## Future Roadmap
* Voice and video
* User profiles
* Direct messages
* Custom server/server list (Discord style)
