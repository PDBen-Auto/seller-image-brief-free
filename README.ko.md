# 판매자 이미지 기획 Free

<!-- product-guide:20261209:start -->

## 워크플로 선택 기준

### `seller-image-brief-free`

촬영을 의뢰하는 판매자를 위해 일반 이미지 프롬프트에 최대 3개 FABE 카드로 고객 질문, 증거, 촬영, 승인 기준을 연결합니다.

**사례 결과와 제한.** 테일게이트 테이블 합성 가이드와 AI 개념: 고객 질문→최대 3개 이미지 요구서. 실제 장착·실사 증거 없음. 전체 사례는 중국어이며 독립 영어판은 없습니다.

[공식 Skill 경로](https://github.com/PDBen-Auto/seller-image-brief-free/blob/main/docs/downloads/seller-image-brief-free/SKILL.md) · [중국어 사례](https://pdben-auto.github.io/seller-image-brief-free/first-use/index.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

사용자가 명시한 출력 언어를 따르고, 지정이 없으면 요청 언어를 따릅니다. 명령, 스킬 ID, JSON 키, 열거값, 단위와 원문 인용은 유지합니다. 번역과 원문을 구분하고 언어로 국가, 통화, 관할을 추정하지 않습니다. 전체 명세의 관련 자료를 읽고 기존 검증과 권한 조건을 적용합니다.

## 설치와 사용

저장소를 내려받거나 복제한 뒤 아래 스킬 디렉터리를 기존 references, scripts, assets 등과 함께 호스트의 스킬 디렉터리에 복사합니다. 이름과 SKILL.md는 유지합니다. 문서 언어만 바꾸는 경우 재설치할 필요가 없습니다. 설치 명령은 선택지이며 설치 또는 활성화 완료를 뜻하지 않습니다.

```sh
git clone https://github.com/PDBen-Auto/seller-image-brief-free.git
```

## 판매자 이미지 기획 Free

`seller-image-brief-free`

제공된 제품 사실과 리뷰로 FABE 기반 최대 세 장의 서로 다른 이미지 기획을 만듭니다. 생성 이미지가 아니라 실행 가능한 제작 지시입니다.

스킬 디렉터리: `skills/seller-image-brief-free`

**구현 근거와 의존성**

텍스트/CSV/표를 읽는 Agent·모델과 제품 자료가 필요합니다. 핵심은 외부 계정/API/네트워크가 없으며 모델 비용은 사용자 환경에 따릅니다. 공개 주장은 근거와 최신 규칙 확인이 필요합니다.

**입력**

필수 제품/분류/버전/시장. 선택 허가 리뷰·사진/치수/시험·언어/비율, 최대 세 장. 사용자 요청 또는 가용 SELLER_IMAGE_NO_UPSELL=1로 업그레이드 안내를 끕니다.

**출력**

대화/Markdown: 근거 범위·구매 질문·최대 세 카드의 F/A/B/E·배치·촬영 각도·짧은 문구·근거 상태·수용 기준과 미확인 사항.

[실행 절차 · 제약과 중단 조건 · 요청 예시](skills/seller-image-brief-free/references/i18n/ko.md)

> 다음 스킬을 사용하세요: `$seller-image-brief-free` — 칸막이 수납함의 분리 사용 이미지는 사실로 기획하되 시험 없이 방수라고 주장하지 않습니다. 한국어로 답하고 근거, 미확인 사항과 작업 권한을 유지하세요.

## 언어 지원과 검증

이 문서는 목적, 전제, 입출력, 절차, 예시와 제약을 다루는 한국어 운영 가이드이며 모든 참고 문서의 문장별 번역은 아닙니다. 상세 기술 자료, 과거 사례, 스크립트 오류, 예제 화면과 이미지는 원래 언어를 유지합니다. 요청 시 해당 언어로 설명할 수 있습니다. 구조, 링크와 핵심 제약을 확인했으나 각 언어 원어민 교정은 수행하지 않았습니다.

전달 전에 입력, 근거, 결측값, 출력 파일과 원래 완료 기준을 대조합니다. 실행하지 않은 단계는 미검증으로 표시하며 스크립트의 정상 종료를 업무 검증 성공으로 취급하지 않습니다.
