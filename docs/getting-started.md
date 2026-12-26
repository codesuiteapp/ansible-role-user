# Linux 사용자와 그룹 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다.

테스트 VM에서 `rolelab` 이름과 UID 23145가 사용 중이 아닌지 확인합니다. 기존 계정에 적용하면 UID와 기본 그룹이 변경될 수 있습니다.

```bash
mkdir -p ~/role-labs/user/roles
cd ~/role-labs/user
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-user.git roles/codesuiteapp.user
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-user roles/codesuiteapp.user`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-user on an isolated host
  hosts: lab
  become: true
  vars:
    create_user: true
    adm_user: rolelab
    adm_group: rolelab
    adm_uid: 23145
    grant_passwordless_sudo: false
  roles:
    - codesuiteapp.user
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml --limit node1
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
id rolelab
getent passwd rolelab
sudo test ! -e /etc/sudoers.d/rolelab && echo 'no role sudo grant'
```

새 계정의 UID가 23145이고 기본 그룹은 rolelab입니다. 새 VM에서 role이 추가한 sudo 파일이 없어야 합니다. 다른 그룹의 sudo 권한은 별도로 확인합니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 같은 입력에서 변경된 작업이 있으면 해당 경로와 이전 상태를 비교하세요.

[README로 돌아가기](../README.md)
