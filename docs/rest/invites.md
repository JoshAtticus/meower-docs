# Chat invites — `/invites`

Auth required. Invites are created via
[`POST /chats/<id>/invites`](chats.md#post-chatschat_idinvites) (or the legacy
`PUT …/members/<u>` when the target isn't a friend).

Invite object:

```json
{"_id": "uuid", "chat_id": "uuid", "chat_nickname": "…", "chat_owner": "…",
 "from": "inviter", "to": "you", "created": 0, "expires": null}
```

`expires` is a unix timestamp or `null` (never). Expired invites are deleted
lazily and treated as 404.

## `GET /invites/`

Your pending invites: `{error, autoget, page#:1, pages:1}`.

## `POST /invites/<invite_id>/accept`

Join the chat — `default` role assigned. Emits `create_chat` to you,
`update_chat` to members, `chat_invites_update`, and a `Server` join message.
`200` — the chat object.

Errors: 404 (unknown/expired invite or deleted chat), 403 `chatFull` (256
members), 403 `chatBanned` + `expires`.

## `DELETE /invites/<invite_id>`

Decline an invite addressed to you, or revoke one. Revoking is allowed for
the invitee, the inviter, or any member with `remove_members`. Emits
`chat_invites_update`. `200 {"error": false}` · Errors: 403/404.

# Invite links — `/invite-links`

Shareable links that let anyone join a group chat. One link per chat
(re-creating returns the existing code).

## `POST /invite-links/chat/<chat_id>`

Create (or fetch) the invite link for a group chat. Requires the
`invite_members` permission; when invites are disabled only the owner or
members with `toggle_invites` may. `200 {"error": false, "code": "<code>"}`.

Errors: 401, 403 `accountBanned`/`chatBanned`/`invitesDisabled`/
`missingPermission`, 404, 429.

## `DELETE /invite-links/chat/<chat_id>`

Revoke the chat's invite link(s). Same permissions as creating.
`200 {"error": false}`.

## `GET /invite-links/<code>`

Preview a link — no auth required (auth adds `is_member`):

```json
{"error": false, "code": "…", "chat_id": "…", "nickname": "…", "icon": "",
 "icon_color": "", "member_count": 12, "is_member": false, "invited_by": "…"}
```

404 when the link or chat doesn't exist, or invites are disabled.

## `POST /invite-links/<code>/join`

Join the chat. Auth required. `200` — the full chat object (also returned
when already a member). Emits `create_chat` to you, `update_chat` to members,
and a `Server` join message.

Errors: 401, 403 `accountBanned`/`chatFull` (256 members)/`chatBanned` +
`expires`, 404, 429.
