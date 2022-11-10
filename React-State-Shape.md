# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* allListings: {}
>* favorites: {}
* }


## After Logging In
* state: {
>* session: { userId : {userId: number, firstName: string} }
>* allListings: { listingId : { listingId : number, address: string, city: string, state: string, zipCode: number, lat: number, lng: number,  name: string, description: string, type: string, beds: number, baths: number, sqft: number, price: number, previewImage: string } }
>* favorites: { listingId : { id: number, listingId: number, userId: number } }
* }


## Clicking on listing

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
* }


## Clicking on my favorites

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
>* messages: {channelId: int, channelMessages: [{messageId: int}]}
* }

## Clicking on my tours

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
>* messages: {channelId: int, channelMessages: [{messageId: int}]}
* }

## Clicking on my listings

* state: {
>* session: { user: {userId: int, username: string, profileImage: string}}
>* servers: {serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string}, serverId: {serverId: int, serverName: string, serverImage: string} }
>* currentServer: { serverId: { serverId : int, serverName: string, serverImage : string, serverChannels : { channelId : { channelId : int, channelName : string }, channelId: { channelId: int, channelName : string } }, serverMembers : {membersObj}, currentChannel : { channelId : { channelObj } }
>* dmRooms: {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}, {dmRoomId: {dmRoomId:int, dmRoomMembers: []}}
>* messages: {channelId: int, channelMessages: [{messageId: int}]}
* }
