# ns-3 (Docker) 개발 루틴 — 호스트에서 수정 · 컨테이너에서 빌드/실행 (0\~10 전체)


---

## 0) 전제/폴더 구조

* **컨테이너 이미지**: `ns3-plc:3.25` (이미 빌드된 상태)
* **컨테이너 이름**: `ns3dev` (아래 명령으로 생성/사용)
* **호스트 편집 경로**: `~/ns3-work/ns-allinone-3.25/ns-3.25`
* **컨테이너 내부 경로**: `/root/ns-allinone-3.25/ns-3.25` *(호스트 폴더가 마운트됨)*

> VS Code로 **호스트 경로**를 열어 수정 → 컨테이너에서 빌드/실행만 수행.

---

## 1) 컨테이너 준비/마운트

```bash
# (필요 시) 이전 컨테이너 정리
docker rm -f ns3dev 2>/dev/null || true

# 컨테이너 생성 및 마운트 (백그라운드)
docker run -d --name ns3dev \
  -v $HOME/ns3-work/ns-allinone-3.25:/root/ns-allinone-3.25 \
  ns3-plc:3.25 sleep infinity

# 셸 진입(컨테이너 내부로 들어감)
docker exec -it ns3dev /bin/bash
```

> 권한 오류가 나면 새 터미널에서 `groups | grep docker || newgrp docker` 후 다시 실행하거나, 임시로 `sudo docker ...`를 사용하세요.

---

## 2) 기본 루틴 (수정 → 빌드 → 실행)

호스트 터미널에서 그대로 실행:

```bash
# plc-phy-example 빌드/실행
docker exec -it ns3dev bash -lc '
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf -j"$(nproc)" && \
  ./waf --run "src/plc/examples/plc-phy-example"
'
```

다른 예제를 실행하려면 마지막 프로그램 경로만 바꾸세요:

```bash
docker exec -it ns3dev bash -lc '
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf -j"$(nproc)" && \
  ./waf --run "src/plc/examples/plc-mac-example"
'
```

---

## 3) 실행 스크립트(추천)

호스트에 스크립트를 만들어 두면 편합니다.

**`~/ns3-work/run.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
EXE=${1:-src/plc/examples/plc-phy-example}     # 기본 실행 대상
docker exec -it ns3dev bash -lc "
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf -j\"\\\$(nproc)\" && \
  ./waf --run \"$EXE\"
"
```

권한 부여:

```bash
chmod +x ~/ns3-work/run.sh
```

사용 예:

```bash
# 기본 예제
~/ns3-work/run.sh

# 다른 예제 실행
~/ns3-work/run.sh src/plc/examples/plc-mac-example
```

---

## 4) 로그를 호스트에 저장

```bash
mkdir -p ~/ns3-work/logs
docker exec -it ns3dev bash -lc '
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf -j"$(nproc)" && \
  ./waf --run "src/plc/examples/plc-phy-example"
' | tee ~/ns3-work/logs/run_$(date +%F_%H%M%S).log
```

---

## 5) 클린/재설정이 필요한 경우만

* **소스(.cc/.h)만 수정**: `./waf` 빌드만으로 충분
* **`wscript` 변경/새 예제 추가**: 한 번은 `configure` 필요
* **완전 초기화**: `distclean` → `configure` → `build`

```bash
# configure (예: debug 프로파일)
docker exec -it ns3dev bash -lc '
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf configure -d debug --enable-examples --disable-python && \
  ./waf -j"$(nproc)"
'

# distclean → configure → build (완전 초기화)
docker exec -it ns3dev bash -lc '
  cd /root/ns-allinone-3.25/ns-3.25 && \
  ./waf distclean && \
  ./waf configure -d debug --enable-examples --disable-python && \
  ./waf -j"$(nproc)"
'
```

---

## 6) n 스윕 자동화 (예: 5, 20, 50, 100)

예제가 `--nNodes` 인자를 받는다고 가정:

```bash
for n in 5 20 50 100; do
  docker exec -it ns3dev bash -lc "
    cd /root/ns-allinone-3.25/ns-3.25 && \
    ./waf -j\"\\\$(nproc)\" && \
    ./waf --run \"src/plc/examples/plc-phy-example --nNodes=$n\"
  " | tee -a ~/ns3-work/logs/sweep.log
done
```

---

## 7) 마운트 확인(트러블슈팅)

컨테이너 안에서 생성한 파일이 호스트에서 보이는지 확인:

```bash
# 컨테이너 안에서
docker exec -it ns3dev bash -lc 'touch /root/ns-allinone-3.25/ns-3.25/HELLO_FROM_CONTAINER'

# 호스트에서 확인
ls ~/ns3-work/ns-allinone-3.25/ns-3.25 | grep HELLO_FROM_CONTAINER
```

---

## 8) Docker 권한 오류가 나올 때

새 터미널은 `docker` 그룹 권한이 없을 수 있습니다.

```bash
# 현재 셸에서 docker 그룹 확인(없으면 0이 아닌 상태)
groups | grep docker || newgrp docker

# 또는 명령마다 임시로 sudo 사용(예시)
# sudo docker exec -it ns3dev bash -lc '...'
```

---

## 9) 컨테이너 관리 커맨드 모음

```bash
# 컨테이너 생성/마운트
docker run -d --name ns3dev \
  -v $HOME/ns3-work/ns-allinone-3.25:/root/ns-allinone-3.25 \
  ns3-plc:3.25 sleep infinity

# 셸 진입
docker exec -it ns3dev /bin/bash

# 종료/삭제(정리)
docker rm -f ns3dev
```

---

## 10) 자주 하는 실수 체크리스트

* `./waf`는 **컨테이너 안에서만** 실행하세요. (호스트에서 실행하면 `python` 없음 등으로 실패)
* 마운트는 **절대경로** 권장: `-v $HOME/ns3-work/...:/root/ns-allinone-3.25`
* 새 터미널에서 `docker` 그룹이 안 잡히면 `newgrp docker` 한 번 실행
* 소스만 바꾸면 `build`만, `wscript/모듈 추가` 바꾸면 `configure` 포함
