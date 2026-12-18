# 사용법

## 가장 쉬운 사용법 (계정 하나, 비전공자용)

교육생 계정의 루트로 콘솔에 로그인 → CloudShell을 열고 아래 한 줄을 붙여 넣습니다.

```bash
echo ; cd ~ && (git -C aws-edu-cleanup pull -q 2>/dev/null || git clone -q https://github.com/yemoyang9-a11y/aws-edu-cleanup.git) && bash ~/aws-edu-cleanup/cleanup.sh
```

맨 앞의 `echo ;`는 붙여 넣을 때 명령 앞에 보이지 않는 글자가 붙어 `command not found`가 나는 것을 막습니다.

1. 지울 목록을 먼저 보여 줍니다(미리보기, 아무것도 지우지 않음).
2. **계정 번호 12자리**를 입력하면 삭제합니다. 그냥 Enter를 누르면 취소됩니다.
3. 남은 리소스가 있으면 5분 간격으로 최대 3번까지 다시 지웁니다.
4. 마지막에 큰 글씨로 결과가 나옵니다.
   - **✅ 정리 완료** → 끝. 창을 닫으면 됩니다.
   - **⚠️ / ❌** → 화면에 나온 보고서 파일(`~/cleanup-report-...txt`)을 담당자에게 보내 주세요. CloudShell 오른쪽 위 *작업 → 파일 다운로드*로 받을 수 있습니다.

단계별 소요 시간은 결과 바로 위에 표로 나옵니다. 이미 끝난 실행을 다시 보려면 같은 CloudShell에서 `python3 ~/aws-edu-cleanup/tools/timing.py`(가장 최근 실행) 또는 `… timing.py <계정번호>`를 실행합니다.

**IAM 사용자도 기본으로 삭제**합니다(비밀번호·액세스 키·MFA 포함). 단, 이 명령을 실행한 IAM 사용자 자신은 남깁니다. 계정 번호를 묻기 직전에 삭제될 사용자 목록이 나오고, 남기려면 Enter로 취소한 뒤 `--keep-iam-users`를 붙여 다시 실행합니다.

옵션: `--preview-only`(미리보기만), `--skip-preview`(미리보기 생략), `--keep-iam-users`(기존 IAM 사용자 유지), `--max-passes N`, `--wait-min M`, `--cfn-wait-min M`(CloudFormation 스택을 기다리는 시간, 기본 5분. 더 오래 걸리는 스택은 AWS가 계속 지우는 동안 다음 회차에서 다시 요청).

## 교육 한 기수 기준 순서

```
교육 전   hub: 계정 생성 → 루트로 부트스트랩 링크 1회 클릭 (정리 역할 설치)
          killswitch: 계정·리전마다 차단 스위치 배포 (hub의 killswitch 명령으로 일괄)
교육 후   hub plan   → 결과 확인 (cfn_predelete → nuke → preclose, 모두 dry-run)
          hub clean  → 실제 삭제
          hub verify → 바로 이어서 남은 리소스 확인 (inventory 모드, CLEAN 확인)
해지 전   preclose --apply 로 남은 구독·트레일 정리 → 루트 콘솔에서 해지 (막히면 리셀러에 요청)
```

계정 한두 개라면 hub 없이 CloudShell에서 `cfn_predelete` → `nuke/cloudshell-oneshot.sh` → `preclose` → `verify` 순서로 각 README의 블록을 붙여 넣으면 됩니다.
verify는 기다릴 필요 없이 정리 직후 실행합니다: `python3 verify/verify_cost.py --mode inventory --all-regions`

## 실행 팁

- 셸에서 변수 이름을 `GROUPS`로 짓지 마세요. bash 내장 변수라 값이 덮어써지지 않습니다. `RGROUPS`처럼 다른 이름을 씁니다.
- 모든 리전을 nuke할 때는(`nuke/run_nuke.sh`) 리전을 4개씩 묶어 `--no-global`로 실행하고, IAM 같은 전역 리소스는 마지막에 `--regions global`로 한 번만 실행합니다.
  ```bash
  RGROUPS=("ap-northeast-2,us-east-1,us-east-2,us-west-2" "ap-northeast-1,ap-southeast-1,eu-west-1,eu-central-1")
  for g in "${RGROUPS[@]}"; do bash nuke/run_nuke.sh --regions "$g" --no-global; done   # 확인 후 --apply
  bash nuke/run_nuke.sh --regions global
  ```

## 공통 규칙

- 모든 스크립트는 **기본이 dry-run**이고, `--apply`를 줄 때만 실제로 바꿉니다.
- 종료 코드: `0` 정상/깨끗함, `1` 문제 남음, `2` 실행 오류, `3` 아직 판정 이르음(verify).
- 보호 대상: `EduCleanupRole` 역할과 `edu-bootstrap*` 스택은 어떤 모듈도 지우지 않습니다.
- 모듈 간 규칙은 `CONTRACTS.md`에 있습니다.
