# Linux 사용자와 그룹 문제 해결

## UID 충돌

`getent passwd 23145`로 소유자를 확인하고 미사용 번호를 선택합니다.

## sudo 규칙 검증 실패

대상의 `/usr/sbin/visudo`와 `/etc/sudoers.d`를 확인합니다.

## 재실행 때 암호가 계속 변경됨

회전 작업을 마친 뒤 `change_passwd`를 끄고 기존 암호를 유지합니다.

[README로 돌아가기](../README.md)
