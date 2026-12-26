# Linux 사용자와 그룹 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `create_user` | true | root가 아닌 사용자의 그룹과 계정을 관리합니다. |
| `adm_user` / `adm_group` | appadm / appadm | 계정과 기본 그룹 이름입니다. |
| `adm_uid` / `adm_gid` | 1000 / 미정의 | 기존 UID와 충돌하지 않게 지정합니다. GID 생략 시 시스템에서 선택합니다. |
| `create_ssh_key` | false | 활성화하면 대상 계정에 .ssh/id_rsa 키 생성을 요청합니다. |
| `change_passwd` / `passwd_adm_user` | false / 미정의 | 활성화 시 Vault로 암호를 전달합니다. 매번 새 해시가 만들어질 수 있습니다. |
| `grant_passwordless_sudo` | false | 활성화하면 visudo 검사 후 /etc/sudoers.d/계정명에 NOPASSWD 규칙을 씁니다. |

[기본 변수](../defaults/main.yml)

[README로 돌아가기](../README.md)
