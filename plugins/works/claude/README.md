# WORKS.MADANG

Version: 0.2.0

Source commit: `3517e41338fff36d200450763455a351dc32a33a`

MCP: `https://works.madang.ai/mcp` — native HTTP + OAuth public client (`none`).

Scope: 광고 `works:read` 하나. 이 패키지는 `works:read works:write`를 요청함(`oauth.scopes`); 업무 쓰기는 동의 화면에서 사용자가 직접 고를 때만 발급되고, 고르지 않으면 `works:read`(쓰기 도구 0)로 연결됩니다. 민감 scope `works:expenses:read`는 광고하지 않고, 명시 요청한 연결에서 회계 부서 그룹 구성원이 동의할 때만 발급됩니다. 토큰·헤더·env 설정이 필요하지 않습니다.

공개 게시 후 설치 이름: `works@madang`. 이 패킷 자체는 공개 게시·서버 제공·OAuth 수용 증거가 아닙니다.
