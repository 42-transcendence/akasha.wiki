
### 방을 만드려고 한다: createNewRoom
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 방을 만들 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 방에 입장하려고 한다: enterRoom
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 방에 입장할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_ALREADY_MEMBER**: 이미 들어와 있는 방입니다.
1. **ERROR_RESTRICTED**: 공개된 방이 아닙니다.
1. **ERROR_WRONG_PASSWORD**: 비밀번호가 틀렸습니다.
1. **ERROR_EXCEED_LIMIT**: 꽉찬 방입니다.
1. **ERROR_CHAT_BANNED**: 방에서 정지당했습니다. [이유도 bans에 포함]
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 방에서 퇴장하려고 한다: leaveRoom
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 방에서 나갈 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_RESTRICTED**: 방장은 나갈 수 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 방에 초대하려고 한다: inviteRoomMember
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 방에 누군가를 초대할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_ALREADY_MEMBER**: (대상이) 이미 들어와 있는 방입니다.
1. **ERROR_SELF**: 나를 초대하려고 했습니다.
1. **ERROR_NOT_FRIEND**: 대상과 친구가 아닙니다. (혹은 대상이 친구를 수락하지 않았음)
1. **ERROR_ENEMY**: 대상이 나를 차단했습니다. (혹은 내가 대상을 차단했음)
1. **ERROR_PERMISSION**: 관리자가 아니라서 비밀번호를 알 수 없습니다. (비밀방에서만 발생함)
1. **ERROR_EXCEED_LIMIT**: 꽉찬 방입니다.
1. **ERROR_CHAT_BANNED**: (대상이) 방에서 정지당했습니다. [이유 _미_포함]
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 방에서 채팅을 금지하려고 한다: muteRoomMember
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 누군가를 제재할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_NO_MEMBER**: 방에 존재하지 않는 멤버입니다.
1. **ERROR_SELF**: 스스로를 제재할 수 없습니다.
1. **ERROR_PERMISSION**: 관리자가 아니어서 제재할 권한이 없습니다.
1. **ERROR_RESTRICTED**: 나보다 상위 수준의 멤버를 제재할 수 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 방에서 강퇴하려고 한다: kickRoomMember
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 누군가를 강퇴할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_NO_MEMBER**: 방에 존재하지 않는 멤버입니다.
1. **ERROR_SELF**: 스스로를 강퇴할 수 없습니다.
1. **ERROR_PERMISSION**: 관리자가 아니어서 강퇴할 권한이 없습니다.
1. **ERROR_RESTRICTED**: 나보다 상위 수준의 멤버를 강퇴할 수 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 제재를 해제하려고 한다: unbanMember
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 누군가를 제재해제할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_SELF**: 나에 대한 제재를 스스로 해제할 수 없습니다.
1. **ERROR_PERMISSION**: 관리자가 아니어서 제재를 해제할 권한이 없습니다.
1. **ERROR_RESTRICTED**: 나보다 상위 수준의 멤버가 제재한 것을 해제할 수 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail) (해당하는 banId가 없는 것일수도 있음.)

### 방 정보를 변경하려고 한다: updateRoom
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 누군가를 방 정보를 변경할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_PERMISSION**: 관리자가 아니어서 방 정보를 변경할 권한이 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 관리자 승급(강등)을 하려고 한다: changeMemberRole (promote or demote)
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 누군가를 승급(강등)시킬 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_NO_MEMBER**: 방에 존재하지 않는 멤버입니다.
1. **ERROR_SELF**: 스스로를 승급(강등)할 수 없습니다.
1. **ERROR_PERMISSION**: _소유자_가 아니어서 관리자를 임명할 권한이 없습니다.
1. **ERROR_RESTRICTED**: 이미 해당 유저가 승급(강등)되어 있어서 이중으로 진행할 수 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 채팅방의 소유권을 양도하려고 한다: handoverRoomOwner (changeAdministrator)
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 방의 소유권을 양도할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_NO_MEMBER**: 방에 존재하지 않는 멤버입니다.
1. **ERROR_SELF**: 스스로에게 소유권을 양도할 수 없습니다.
1. **ERROR_PERMISSION**: _소유권_이 없어서 양도할 수 없습니다.
1. **ERROR_RESTRICTED**: 관리자가 아닌 유저에게 양도할 수 없습니다. 먼저 대상을 승급시키고 양도하세요. (안전상 재확인 목적도 있고, 양도가 role을 swap하는 것으로 이루어지기 때문임)
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 채팅방을 해체하려고 한다: destroyRoom (removeRoom)
1. **SUCCESS**: 성공했습니다.
1. **ERROR_ACCOUNT_BAN**: 당신은 채팅방을 해체할 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_RESTRICTED**: 나를 제외한 멤버가 남아있으면 채팅방을 해체할 수 없습니다.
1. **ERROR_PERMISSION**: 소유자가 아니어서 채팅방을 해체할 권한이 없습니다.
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### 메시지를 보내려고 한다: sendMessage
1. **SUCCESS**: 성공했습니다.
1. **ERROR_RESTRICTED**: 보낼 수 없는 채팅 내용입니다. (현재는 ""-빈 문자열만 여기에 해당함.)
1. **ERROR_ACCOUNT_BAN**: 당신은 채팅을 보낼 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_NO_ROOM**: 존재하지 않는 방입니다.
1. **ERROR_UNJOINED**: 내가 소속된 방이 아닙니다.
1. **ERROR_CHAT_BANNED**: 이 방에서 채팅을 보낼 수 없습니다. [이유도 bans에 포함]
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)

### *다이렉트* 메시지를 보내려고 한다: sendDirect
1. **SUCCESS**: 성공했습니다.
1. **ERROR_RESTRICTED**: 보낼 수 없는 채팅 내용입니다. (현재는 ""-빈 문자열만 여기에 해당함.)
1. **ERROR_ACCOUNT_BAN**: 당신은 채팅을 보낼 수 없습니다. (계정의 활동정지의 의미)
1. **ERROR_SELF**: 나에게 채팅은 지원하지 않습니다.
1. **ERROR_NOT_FRIEND**: 대상과 친구가 아닙니다. (혹은 대상이 친구를 수락하지 않았음)
1. **ERROR_ENEMY**: 대상이 나를 차단했습니다. (혹은 내가 대상을 차단했음)
1. **ERROR_UNKNOWN**: 알 수 없는 오류로 실패했습니다. (DB Fail)
