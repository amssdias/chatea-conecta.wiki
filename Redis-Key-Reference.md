# Redis Keys Documentation

## General Notes

- All usernames stored in Redis are normalized to **lowercase** for consistency and case-insensitive lookups.
- The original username casing is preserved separately and can be retrieved through the user ID mapping.

---

## Username Storage

### `REDIS_ALL_USERNAMES_KEY = f"{REDIS_NAMESPACE}:users:usernames"`

Stores a Redis **set** containing all usernames currently tracked by the chat system.

### Purpose

- Allows fast lookup of existing usernames
- Ensures username uniqueness in a case-insensitive way
- Keeps track of active usernames in normalized format

### Behavior

- When a user joins the chat, their username is added to this set in **lowercase**
- When a user leaves the chat, their lowercase username is removed from this set

### Important

- This key only stores usernames in lowercase
- It should not be used to recover the original display version of the username

---

## Username / User ID Mapping

### `ID_TO_USERNAME_KEY = f"{REDIS_NAMESPACE}:user:id:{user_id}"`

Stores the **real username** associated with a given user ID.

### Purpose

- Preserves the original username format
- Allows recovering the display name from the internal user ID

---

### `USERNAME_TO_UUID_KEY = f"{REDIS_NAMESPACE}:user:username:{username}"`

Stores the mapping from a normalized username to its corresponding user ID / UUID.

### Purpose

- Allows resolving a username into the internal user identifier
- Supports reverse lookup when working with usernames from the client side

### Important

- Since usernames are normalized, the `username` part used in this key should be treated as lowercase

---

## User Notification Group

### `USER_NOTIFICATION_GROUP = f"{REDIS_NAMESPACE}.user.inbox.{user_id}"`

Represents the notification group for a specific user.

### Purpose

This group is used to deliver direct notifications to a user, especially for private chat invitations.

### How it works

- Each user has their own inbox-style notification group
- When one user wants to start a private chat with another user, the invite is sent to the target user's notification group
- This allows the invited user to receive the private chat request in real time
- Once both users are connected through the invite flow, the application can create or use the correct private chat group for communication

### Why this exists

This group acts as an intermediate communication channel before the actual private chat room is used.

---

## Celery Task Lock

### `TASK_LOCK_KEY = "send_random_messages_task_lock"`

Stores a lock key used to prevent multiple Celery tasks from being started for the same background message flow.

### Purpose

Only one `send_random_messages` task should run at a time.

### Behavior

- When the first user enters the chat, the Celery task responsible for sending random messages is started
- A lock key is stored so the system knows the task is already running
- If another user joins while the task is active, the system checks this key and avoids starting a duplicate task

### Why this exists

Without this key, multiple users joining at nearly the same time could trigger multiple Celery tasks, causing duplicated message sending and inconsistent behavior.

---

## Active Users Flag

### `REDIS_HAS_ACTIVE_USERS_KEY = f"{REDIS_NAMESPACE}:users:has_online"`

Stores a flag indicating whether there are currently active users connected to the chat.

### Purpose

Provides a quick way to know if the chat has any connected users without needing to inspect all user-related data.

### Behavior

- If at least one user is online, this key should exist
- When a user leaves, the system checks whether there are still users connected
- If no users remain, this key is deleted
- If users are still online, the key is kept

### Why this exists

This key is useful for quickly deciding whether background processes, such as random bot messaging, should continue running.

---

## Private Chat Group Name

### `USER_PRIVATE_GROUP = "private-{}-{}"`

Represents the naming format used to create a private chat group between two users.

### Purpose

Defines the group name used for direct communication between two specific users.

### Format

The placeholders represent the IDs of the two users:

- first user ID
- second user ID

Example:

`private-12-45`

### Usage

- This group name is used as the communication channel for a private chat between two users
- On the frontend, this name is built by the function:

`ChatView._getPrivateChatGroupName`

### Important

- Both user IDs must be placed consistently to avoid generating different group names for the same pair of users
- If ordering is not enforced, the same private chat could accidentally generate two different group names

---

## Summary

### Lowercase username keys

- `REDIS_ALL_USERNAMES_KEY`
- `USERNAME_TO_UUID_KEY`

These should use lowercase usernames for normalization.

### Original username source

- `ID_TO_USERNAME_KEY`

This should be used when the application needs the real display username.

### Real-time communication groups

- `USER_NOTIFICATION_GROUP`
- `USER_PRIVATE_GROUP`

These are used for notifications and private chat communication.

### Runtime state keys

- `TASK_LOCK_KEY`
- `REDIS_HAS_ACTIVE_USERS_KEY`

These help control background execution and connected-user state.