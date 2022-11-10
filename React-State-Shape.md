# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* allListings: {}
>* favorites: {}
* }


## After Logging In
* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* allListings: { listingId : { listingId : int, address: string, city: string, state: string, zipCode: int, lat: float,  serverName : string, serverImage : string }, serverId: { serverId : int, serverName : string, serverImage : string }, serverId: { serverId : int, serverName : string, serverImage : string } }
>* favorites: { dmRoomId: { dmRoomId:int, dmRoomMembers: [] }, { dmRoomId: { dmRoomId : int, dmRoomMembers : [] }, { dmRoomId : { dmRoomId : int, dmRoomMembers : [] } }
* }


## Clicking on a server

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
* }


## Clicking on a channel

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
>* messages: {channelId: int, channelMessages: [{messageId: int}]}
* }
