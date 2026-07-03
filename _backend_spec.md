# Merry People 리뉴얼 — 백엔드 데이터/API 설계 명세

> 대상: 결혼정보회사 Merry People 리뉴얼 5대 신규기능
> ① AI 매칭 · ② 회원용 앱(유저단) · ③ 유료 파티 · ④ 프리미엄(틴더형 무제한 매칭) · ⑤ 관리자 UX 개선
> 산출물 화면: 단일 통합 HTML, 역할(U=User / M=Manager / A=Admin) 전환

---

## 0. 설계 전제 · 기존 스키마 규약 (반드시 준수)

신규 테이블/컬럼은 아래 기존 컨벤션을 그대로 따른다.

| 항목 | 규약 |
|---|---|
| 테이블명 | `t_` 접두 + snake_case (예: `t_member_matching`) |
| PK | `seq BIGINT AUTO_INCREMENT PRIMARY KEY` |
| FK 네이밍 | `xxx_seq` (논리 FK, MyBatis `association`/`select`로 조인) |
| Y/N 플래그 | `CHAR(1)` 기본값 `'N'` |
| 감사 컬럼(GeneralVO 상속) | `created_date`, `created_by`, `created_ip`, `modified_date`, `modified_by`, `modified_ip`, `is_deleted CHAR(1) DEFAULT 'N'` |
| 일시 컬럼 | 본 프로젝트는 날짜/일시를 `VARCHAR`(예: `yyyyMMddHHmmss` 또는 `yyyy-MM-dd`)로 저장. 신규도 동일하게 `VARCHAR(14/19)` 사용(`DateUtil` 호환) |
| 소프트 삭제 | 물리 삭제 금지, `is_deleted='Y'` |
| API prefix | `/api/...`, 관리자단은 인증 후 `Authentication`/`UserDetailsHelper` 검증 |
| 응답 래퍼 | `ResponseEntityUtil.success/error/list/customList` |

> 본 명세에서 컬럼 타입은 논리 타입으로 표기한다(`VARCHAR`, `INT`, `BIGINT`, `CHAR(1)`, `TEXT`, `DECIMAL`). 감사 7개 컬럼은 지면상 각 테이블에서 `+ 감사컬럼(GeneralVO)`로 축약한다.

### 0.1 역할(Role) 재정의 (LOCKED)

| Role | 설명 | 변경 |
|---|---|---|
| `ROLE_ADMIN` | 관리자. AI 추천 수락 가능, 모든 권한 | 유지 |
| `ROLE_MANAGER_SUPPORT` | 지원매니저. AI 추천 검토·수락 | 유지 |
| `ROLE_MANAGER_ADVICE` | 상담매니저. AI 추천 검토·수락 | 유지 |
| ~~`ROLE_MANAGER_MATCHING`~~ | 매칭매니저 | **폐지** — AI 매칭으로 대체 |
| `ROLE_USER` (NORMAL) | 회원(앱 사용자) | 유지 |

마이그레이션: 기존 `t_member.matching_manager_seq`는 폐지하지 않고 **유지(이력 보존)**하되, 신규 추천 책임자는 `t_member_ai_recommend.reviewed_by`로 이관. 기존 `ROLE_MANAGER_MATCHING` 보유 계정은 배치로 `ROLE_MANAGER_SUPPORT`로 승계.

### 0.2 회원 등급 모델 (기존 유지 + 프리미엄 플래그)

- `t_member.member_type` : `R/A/S/E` (회원 분류)
- `t_member.program_type` : `Silver/Gold/Black/Special` 계열 9단계 (서비스 레벨)
- **프리미엄은 별도 등급이 아니라 위 등급 위에 얹는 플래그** → `t_member.is_premium` 추가
- 일반 회원: `match_num/match_num_max`, `meeting_cnt` 한도 내에서 AI 추천 매칭
- 프리미엄 회원: 틴더형 무제한 스와이프, 상호 좋아요 시 즉시 매칭 → 관리자 스케줄

---

## ① AI 매칭

매칭매니저의 수기 매칭을 **AI 추천 엔진 + 매니저/관리자 검토수락**으로 대체.
핵심 흐름: `추천 생성(배치/온디맨드) → 점수·랭킹 산출 → 매니저 검토(수락/거절) → 수락 시 t_member_matching 생성`.

### 1.1 신규 테이블

#### `t_ai_match_run` — 추천 생성 실행(배치/요청) 단위
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `target_member_seq` | BIGINT | 추천 대상 회원(=t_member.seq) |
| `run_type` | VARCHAR(20) | `BATCH` / `ONDEMAND` / `REMATCH` |
| `algo_version` | VARCHAR(20) | 알고리즘 버전(예: `v1.3`) |
| `candidate_cnt` | INT | 평가한 후보 수 |
| `result_cnt` | INT | 최종 추천 건수 |
| `status` | VARCHAR(20) | `RUNNING`/`DONE`/`FAILED` |
| `started_date` | VARCHAR(19) | |
| `finished_date` | VARCHAR(19) | |
| `error_msg` | TEXT | 실패 사유 |
| + 감사컬럼(GeneralVO) | | |

#### `t_member_ai_recommend` — 추천 결과(대상↔후보 1건)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `run_seq` | BIGINT | t_ai_match_run.seq |
| `member_seq` | BIGINT | 추천 대상 |
| `candidate_seq` | BIGINT | 추천 후보(=t_member.seq) |
| `total_score` | DECIMAL(6,2) | 종합 점수(0~100) |
| `rank_no` | INT | 대상 기준 추천 순위 |
| `score_detail_json` | TEXT | 9가중치별 부분점수(JSON) |
| `status` | VARCHAR(20) | `PENDING`/`ACCEPTED`/`REJECTED`/`EXPIRED` |
| `reject_reason_code` | VARCHAR(30) | 거절사유 코드(아래 코드표) |
| `reject_reason_desc` | VARCHAR(500) | 거절 상세 |
| `reviewed_by` | BIGINT | 수락/거절 처리자(t_user/admin seq) |
| `reviewed_role` | VARCHAR(30) | `ADMIN`/`MANAGER_SUPPORT`/`MANAGER_ADVICE` |
| `reviewed_date` | VARCHAR(19) | |
| `matching_seq` | BIGINT | 수락 시 생성된 t_member_matching.seq |
| `expire_date` | VARCHAR(19) | 추천 만료 |
| + 감사컬럼(GeneralVO) | | |

> UNIQUE: `(member_seq, candidate_seq, run_seq)` — 동일 실행 내 중복 추천 방지.

#### `t_ai_score_weight` — 점수 가중치 프로파일(등급/버전별)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `profile_name` | VARCHAR(50) | 예: `DEFAULT`, `PREMIUM`, `program_type별` |
| `algo_version` | VARCHAR(20) | |
| `job_w`,`education_w`,`age_w`,`religion_w`,`appearance_w`,`personality_w`,`family_w`,`economic_w`,`others_w` | INT | **MemberIdeal 9가중치와 1:1 매핑** |
| `hard_filter_json` | TEXT | 하드 컷(나이범위·종교·자녀·기혼 등) 규칙 |
| `use_yn` | CHAR(1) | |
| + 감사컬럼(GeneralVO) | | |

#### `t_ai_recommend_log` — 처리 이력(감사 추적)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `recommend_seq` | BIGINT | t_member_ai_recommend.seq |
| `action` | VARCHAR(20) | `CREATE`/`VIEW`/`ACCEPT`/`REJECT`/`EXPIRE` |
| `actor_seq` | BIGINT | 처리자 |
| `actor_role` | VARCHAR(30) | |
| `memo` | VARCHAR(500) | |
| `action_date` | VARCHAR(19) | |
| + 감사컬럼(GeneralVO) | | |

거절사유 코드(`reject_reason_code`) 예: `AGE_GAP`, `RELIGION_MISMATCH`, `REGION`, `INCOME`, `ALREADY_MATCHED`, `LOW_SCORE`, `MEMBER_REQUEST`, `ETC` → 공통코드 그룹 `AI_REJECT_REASON`로 관리.

### 1.2 기존 스키마 매핑
- 점수 산출 입력: `t_member_ideal`의 9가중치 + `priority_age/age_type/education_type/religion_type/children_type` 하드필터, 양측 `t_member`(age, religion, height 등).
- 수락 시: `t_member_ai_recommend` → **기존 `t_member_matching` insert**(`member_seq`, `matching_member_seq=candidate_seq`, `matching_type='AI'`). 양측 수락 컬럼(`matching_yn`/`matching_partner_yn`)은 기존 흐름 재사용.
- 한도 차감: 수락 시 일반 회원은 기존 `MemberService.addSuggestCnt`/`minusMeetingCnt` 로직과 동일하게 `t_member.match_num`/`suggest_cnt` 반영.
- `t_member.matching_manager_seq`는 읽기전용 이력으로만 유지.

### 1.3 핵심 REST 엔드포인트
| Method | Path | 역할 | 설명 |
|---|---|---|---|
| POST | `/api/ai/match/run` | M/A | 대상 회원 추천 생성(온디맨드). body: `targetMemberSeq` |
| POST | `/api/ai/match/run/batch` | A | 전체/조건 회원 일괄 추천(스케줄러 연동) |
| GET | `/api/ai/recommend/list` | M/A | 추천 검토 큐(필터: status, memberSeq, manager, score) — 페이징 |
| GET | `/api/ai/recommend/{seq}` | M/A | 추천 상세 + `score_detail_json` 9항목 분해 |
| POST | `/api/ai/recommend/{seq}/accept` | M/A | 수락 → t_member_matching 생성, 로그 적재 |
| POST | `/api/ai/recommend/{seq}/reject` | M/A | 거절. body: `rejectReasonCode`, `rejectReasonDesc` |
| GET | `/api/ai/score/weight` / POST `/save` | A | 가중치 프로파일 조회/저장 |
| GET | `/api/ai/recommend/{seq}/log` | M/A | 처리 이력 |

---

## ② 회원용 앱 (유저단)

회원이 직접 로그인하는 모바일 앱. 회원 로그인 주체는 기존 **`t_member`** (영업/관리 대상)이며, 앱 인증/세션/디바이스/알림 레이어를 신설한다.

> 설계 결정: 기존 `t_user`는 관리자 측 NORMAL 계정 체계이므로 재사용하지 않고, **회원 앱 계정은 `t_member`에 직접 연결**한다(`member_seq`). 로그인 식별자(휴대폰/이메일)와 비밀번호는 `t_member_account`에 분리 저장(t_member 150필드 오염 방지).

### 2.1 신규 테이블

#### `t_member_account` — 앱 로그인 자격
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | t_member.seq (UNIQUE) |
| `login_id` | VARCHAR(100) | 휴대폰/이메일 |
| `password` | VARCHAR(255) | BCrypt 해시 |
| `sns_type` | VARCHAR(20) | `KAKAO`/`APPLE`/`NONE` (kakao_id 기존 t_member 보유) |
| `sns_id` | VARCHAR(100) | |
| `status` | VARCHAR(20) | `ACTIVE`/`LOCKED`/`WITHDRAWN` |
| `last_login_date` | VARCHAR(19) | |
| `pwd_modified_date` | VARCHAR(19) | |
| + 감사컬럼(GeneralVO) | | |

#### `t_member_session` — 앱 세션/리프레시 토큰
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | |
| `refresh_token` | VARCHAR(255) | |
| `access_jti` | VARCHAR(64) | JWT id(블랙리스트 연동) |
| `device_seq` | BIGINT | t_member_device.seq |
| `issued_date` | VARCHAR(19) | |
| `expire_date` | VARCHAR(19) | |
| `revoked_yn` | CHAR(1) | |
| + 감사컬럼(GeneralVO) | | |

#### `t_member_device` — 디바이스/푸시 토큰
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | |
| `device_uuid` | VARCHAR(100) | |
| `platform` | VARCHAR(10) | `IOS`/`AND` |
| `push_token` | VARCHAR(255) | FCM/APNs 토큰 |
| `app_version` | VARCHAR(20) | |
| `push_enabled_yn` | CHAR(1) | 디바이스 단위 푸시 허용 |
| `last_active_date` | VARCHAR(19) | |
| + 감사컬럼(GeneralVO) | | |

> UNIQUE: `(member_seq, device_uuid)`.

#### `t_member_notification` — 알림함(인앱)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | 수신자 |
| `noti_type` | VARCHAR(30) | `MATCH`/`LIKE`/`PARTY`/`CONSULT`/`SYSTEM` |
| `title` | VARCHAR(200) | |
| `body` | VARCHAR(500) | |
| `link_type` | VARCHAR(30) | 딥링크 대상(예: `RECOMMEND`,`PARTY`) |
| `link_ref_seq` | BIGINT | 대상 PK |
| `read_yn` | CHAR(1) | |
| `sent_date` | VARCHAR(19) | |
| `read_date` | VARCHAR(19) | |
| + 감사컬럼(GeneralVO) | | |

#### `t_member_noti_setting` — 알림 설정(회원 단위)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | UNIQUE |
| `push_all_yn` | CHAR(1) | 전체 |
| `match_yn`,`like_yn`,`party_yn`,`consult_yn`,`marketing_yn` | CHAR(1) | 카테고리별 |
| `night_mute_yn` | CHAR(1) | 야간 방해금지 |
| + 감사컬럼(GeneralVO) | | |

### 2.2 기존 스키마 매핑
- 프로필 표시: 기존 `t_member` + `t_member_file`(사진), `t_member_ideal`(이상형) 그대로 노출.
- `t_member.kakao_id`, `last_clicked_date` 활용. 앱 로그인 성공 시 `t_member.last_clicked_date` 갱신.
- 회원이 보는 추천: `t_member_ai_recommend`(status=ACCEPTED), 매칭: `t_member_matching`.

### 2.3 핵심 REST 엔드포인트 (`/api/app/...`, ROLE_USER)
| Method | Path | 설명 |
|---|---|---|
| POST | `/api/app/auth/login` | 로그인 → access/refresh 발급, 세션 생성 |
| POST | `/api/app/auth/sns` | 카카오/애플 로그인 |
| POST | `/api/app/auth/refresh` | 토큰 재발급 |
| POST | `/api/app/auth/logout` | 세션 revoke |
| POST | `/api/app/device/register` | 디바이스/푸시토큰 등록·갱신 |
| DELETE | `/api/app/device/{uuid}` | 디바이스 해제 |
| GET/POST | `/api/app/noti/setting` | 알림 설정 조회/저장 |
| GET | `/api/app/noti/list` | 알림함(페이징) |
| POST | `/api/app/noti/{seq}/read` | 읽음 처리 |
| GET | `/api/app/profile/me` | 내 프로필(t_member 뷰) |
| GET | `/api/app/recommend/list` | 내 AI 추천(ACCEPTED) |

---

## ③ 유료 파티

오프라인 파티 마스터 + 참가자(N:N) + 결제/체크인. 기존 `t_member_meeting`은 1:1 미팅 위주의 부분구현이므로, 파티는 **별도 마스터 테이블**로 분리한다.

### 3.1 신규 테이블

#### `t_party` — 파티 마스터
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `title` | VARCHAR(200) | 타이틀 |
| `intro` | TEXT | 소개 |
| `poster_file_group_seq` | BIGINT | 포스터(기존 파일그룹 체계 재사용) |
| `party_date` | VARCHAR(8) | 일자 `yyyyMMdd` |
| `start_time` | VARCHAR(5) | `HH:mm` |
| `end_time` | VARCHAR(5) | |
| `location` | VARCHAR(300) | 장소 |
| `location_zip`,`location_lat`,`location_lng` | VARCHAR | 지도 |
| `fee` | INT | 참가비(원) |
| `capacity` | INT | 정원 |
| `applied_cnt` | INT | 신청수(집계 캐시) |
| `target_member_type` | VARCHAR(50) | 대상 분류 `R,A,S,E` CSV |
| `target_program_type` | VARCHAR(100) | 대상 레벨 CSV |
| `target_gender` | VARCHAR(10) | `M`/`F`/`ALL` |
| `target_premium_yn` | CHAR(1) | 프리미엄 전용 여부 |
| `status` | VARCHAR(20) | `DRAFT`/`OPEN`/`CLOSED`/`DONE`/`CANCELED` |
| `apply_start_date`,`apply_end_date` | VARCHAR(19) | 모집 기간 |
| + 감사컬럼(GeneralVO) | | |

#### `t_party_participant` — 참가자(N:N)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `party_seq` | BIGINT | t_party.seq |
| `member_seq` | BIGINT | t_member.seq |
| `apply_date` | VARCHAR(19) | |
| `apply_status` | VARCHAR(20) | `APPLIED`/`CONFIRMED`/`WAITLIST`/`CANCELED` |
| `payment_seq` | BIGINT | t_party_payment.seq |
| `pay_status` | VARCHAR(20) | `UNPAID`/`PAID`/`REFUNDED` |
| `checkin_yn` | CHAR(1) | 현장 체크인 |
| `checkin_date` | VARCHAR(19) | |
| `seat_no` | VARCHAR(20) | 좌석/번호표 |
| + 감사컬럼(GeneralVO) | | |

> UNIQUE: `(party_seq, member_seq)` — 중복 신청 방지.

#### `t_party_payment` — 파티 결제
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `party_seq` | BIGINT | |
| `member_seq` | BIGINT | |
| `amount` | INT | |
| `pay_method` | VARCHAR(20) | `CARD`/`CASH`/`TRANSFER`/`APP` |
| `pg_tid` | VARCHAR(100) | PG 거래 ID |
| `pay_status` | VARCHAR(20) | `PAID`/`CANCELED`/`REFUNDED` |
| `paid_date` | VARCHAR(19) | |
| `refund_amount` | INT | |
| `refund_date` | VARCHAR(19) | |
| + 감사컬럼(GeneralVO) | | |

### 3.2 기존 스키마 매핑
- 포스터/이미지: 기존 파일그룹(`file_group_seq` + `t_member_file`와 동일한 FileDetail 체계) 재사용.
- 정산: 기존 `t_member_payment`(회비)와 분리, 단 회원 결제 통합 리포트(`TotalPaymentSum`)에 파티 매출을 합산하도록 집계 쿼리 확장.
- `t_member_meeting`(파티 부분구현)은 1:1 미팅/소개팅 기록으로 역할 한정, 파티 N:N은 신규 테이블 사용. 기존 데이터는 마이그레이션 스크립트로 `t_party`/`t_party_participant`에 1회 이관 검토.

### 3.3 핵심 REST 엔드포인트
| Method | Path | 역할 | 설명 |
|---|---|---|---|
| GET | `/api/party/list` | M/A | 파티 목록(상태·기간 필터, 페이징) |
| POST | `/api/party/save` | M/A | 파티 생성/수정(포스터 업로드 포함) |
| POST | `/api/party/{seq}/status` | M/A | 상태 변경(OPEN/CLOSED/CANCELED) |
| GET | `/api/party/{seq}/participants` | M/A | 참가자 명단·결제·체크인 현황 |
| POST | `/api/party/{seq}/participant/{pseq}/checkin` | M/A | 현장 체크인 |
| GET | `/api/app/party/list` | U | 앱: 신청 가능 파티(대상등급 필터 적용) |
| GET | `/api/app/party/{seq}` | U | 앱: 파티 상세 |
| POST | `/api/app/party/{seq}/apply` | U | 앱: 신청(정원/대상 검증) |
| POST | `/api/app/party/{seq}/pay` | U | 앱: 결제(PG 연동) |
| POST | `/api/app/party/{seq}/cancel` | U | 앱: 취소/환불 요청 |

---

## ④ 프리미엄 (틴더형 무제한 매칭)

`t_member.is_premium='Y'`인 회원은 스와이프 UI에서 무제한 노출/좋아요, 상호 좋아요 시 즉시 매칭 생성 → 관리자가 스케줄.

### 4.1 기존 테이블 컬럼 추가 — `t_member`
| 추가 컬럼 | 타입 | 설명 |
|---|---|---|
| `is_premium` | CHAR(1) DEFAULT 'N' | 프리미엄 플래그 |
| `premium_start_date` | VARCHAR(8) | 시작 |
| `premium_expire_date` | VARCHAR(8) | 만료(기존 expired_date와 별개로 프리미엄 권한) |
| `swipe_visible_yn` | CHAR(1) DEFAULT 'Y' | 스와이프 풀 노출 여부(숨김 설정) |

> 일반/프리미엄 분기는 등급(member_type/program_type) 위에 얹는 **단일 플래그**로만 결정. 등급 9단계 구조는 변경 없음.

### 4.2 신규 테이블

#### `t_member_swipe` — 스와이프(좋아요/패스) 기록
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | 행위자 |
| `target_seq` | BIGINT | 대상 회원 |
| `action` | VARCHAR(10) | `LIKE`/`PASS`/`SUPER` |
| `swipe_date` | VARCHAR(19) | |
| `is_mutual_yn` | CHAR(1) | 상호 좋아요 성립 시 `Y` |
| `match_seq` | BIGINT | 성립 시 t_member_matching.seq |
| + 감사컬럼(GeneralVO) | | |

> UNIQUE: `(member_seq, target_seq)` — 1인당 1대상 1회. 상호 LIKE 판정은 `(target_seq=A, member_seq=B, action=LIKE)` 역방향 존재 여부로 산출.

#### `t_member_block` — 차단/숨김
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `member_seq` | BIGINT | 차단 주체 |
| `target_seq` | BIGINT | 차단 대상 |
| `block_type` | VARCHAR(10) | `BLOCK`/`HIDE`/`REPORT` |
| `reason` | VARCHAR(300) | |
| + 감사컬럼(GeneralVO) | | |

> 노출 풀 산정 시 양방향 `t_member_block` 제외, 이미 스와이프한 대상 제외, `swipe_visible_yn='Y'` 만 포함.

#### `t_premium_match_schedule` — 상호매칭 후 관리자 스케줄
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `match_seq` | BIGINT | t_member_matching.seq |
| `member_seq`,`partner_seq` | BIGINT | 양측 |
| `schedule_status` | VARCHAR(20) | `PENDING`/`SCHEDULED`/`DONE`/`CANCELED` |
| `meeting_date` | VARCHAR(8) | |
| `meeting_time` | VARCHAR(5) | |
| `location` | VARCHAR(300) | |
| `assigned_manager_seq` | BIGINT | 담당자 |
| `memo` | VARCHAR(500) | |
| + 감사컬럼(GeneralVO) | | |

### 4.3 기존 스키마 매핑
- 상호 좋아요 성립 → **기존 `t_member_matching` 즉시 insert**(`matching_type='PREMIUM'`, 양측 `matching_yn='Y'`/`matching_partner_yn='Y'`). 일반 회원의 `match_num` 한도 차감 로직은 **프리미엄에는 미적용**(무제한).
- 후속 미팅 일정은 `t_premium_match_schedule`로 관리하되 확정 시 기존 `t_member_meeting`에도 기록(일정 통합 캘린더 호환).
- 스와이프 노출 풀: `t_member` 기본정보 + `t_member_file` 대표사진 + `t_member_ideal` 조건 기반 1차 필터.

### 4.4 핵심 REST 엔드포인트 (`/api/app/swipe/...`, ROLE_USER)
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/app/swipe/deck` | 노출 카드 덱(차단/기스와이프/숨김 제외) |
| POST | `/api/app/swipe` | 좋아요/패스. body: `targetSeq`,`action` → 상호면 즉시 매칭 |
| GET | `/api/app/swipe/likes/received` | 나를 좋아요한 목록(프리미엄 전용) |
| POST | `/api/app/block` | 차단/숨김/신고 |
| DELETE | `/api/app/block/{targetSeq}` | 차단 해제 |
| POST | `/api/admin/premium/toggle` | (A) 회원 프리미엄 부여/해제 |
| GET | `/api/admin/premium/match/schedule/list` | (M/A) 상호매칭 스케줄 큐 |
| POST | `/api/admin/premium/match/schedule/{seq}/save` | (M/A) 일정 확정 |

---

## ⑤ 등급별 서비스 정책 (레벨 기준 서비스)

`member_type`×`program_type` 또는 `is_premium` 조합별로 제공 서비스(추천 수, 미팅 수, 파티 우선권, 스와이프 무제한 등)를 **데이터로 정의**해 관리자 UX에서 편집 가능하게 한다(하드코딩 제거).

### 5.1 신규 테이블

#### `t_service_policy` — 등급별 서비스 정책
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `policy_name` | VARCHAR(100) | 표시명 |
| `member_type` | VARCHAR(10) | `R/A/S/E` (NULL=무관) |
| `program_type` | VARCHAR(20) | 9단계 레벨 (NULL=무관) |
| `is_premium` | CHAR(1) | 프리미엄 정책 여부 |
| `match_num_max` | INT | 기본 잔여 매칭 한도 |
| `meeting_cnt_max` | INT | 미팅 한도 |
| `monthly_recommend_cnt` | INT | 월 AI 추천 제공 수 |
| `unlimited_swipe_yn` | CHAR(1) | 무제한 스와이프 |
| `party_priority_yn` | CHAR(1) | 파티 우선신청 |
| `consult_quota` | INT | 상담 횟수 |
| `priority_score` | INT | 추천 노출 우선도 |
| `valid_from`,`valid_to` | VARCHAR(8) | 정책 유효기간 |
| `use_yn` | CHAR(1) | |
| + 감사컬럼(GeneralVO) | | |

> UNIQUE 후보키: `(member_type, program_type, is_premium, valid_from)`. 매칭 우선순위: 가장 구체적인(=NULL 적은) 정책 우선 적용.

#### `t_service_policy_item` — 정책 세부 서비스 항목(확장 가능 N행)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| `seq` | BIGINT PK | |
| `policy_seq` | BIGINT | t_service_policy.seq |
| `item_code` | VARCHAR(40) | 서비스 코드(공통코드 `SERVICE_ITEM`) |
| `item_value` | VARCHAR(100) | 수치/Y·N/텍스트 |
| `sort_no` | INT | |
| + 감사컬럼(GeneralVO) | | |

### 5.2 기존 스키마 매핑
- 회원 가입/결제 시 `t_member_payment`로 결제되면, 해당 등급에 매칭되는 `t_service_policy`를 조회해 `t_member.match_num_max`, `meeting_cnt` 초기값을 세팅(현재 수기 입력을 정책 기반 자동화).
- 기존 `t_member.member_type`/`program_type`/`program_type_desc`를 정책 키로 그대로 사용 → 신규 등급 컬럼 불필요.
- AI 추천 생성량은 `monthly_recommend_cnt`를, 스와이프 무제한은 `unlimited_swipe_yn`(프리미엄)을 참조.

### 5.3 핵심 REST 엔드포인트
| Method | Path | 역할 | 설명 |
|---|---|---|---|
| GET | `/api/service/policy/list` | M/A | 정책 목록 |
| GET | `/api/service/policy/{seq}` | M/A | 정책 + 세부항목 |
| POST | `/api/service/policy/save` | A | 정책/세부항목 저장 |
| POST | `/api/service/policy/{seq}/use` | A | 사용/중지 토글 |
| GET | `/api/service/policy/resolve` | M/A | 회원 등급으로 적용 정책 해석(`memberSeq`) |
| GET | `/api/app/membership/benefit` | U | 앱: 내 등급 혜택 표시 |

---

## ⑥ 관리자 UX 개선 — 데이터 영향 요약

UX 개선은 신규 도메인 테이블보다 **조회/집계·역할 메뉴 재구성**이 중심. 추가 권장 항목만 정리.

- **AI 추천 검토 대시보드**: `t_member_ai_recommend`(status별), `t_ai_match_run` 집계 뷰. 신규 메뉴 권한은 `t_author_role`에 `MANAGER_SUPPORT/ADVICE/ADMIN` 매핑 추가.
- **통합 일정**: `t_premium_match_schedule` + `t_member_meeting` + `t_party`를 합친 캘린더 조회 API `/api/admin/calendar`.
- **알림 발송 콘솔**: `t_member_notification` 대량 발송(파티/공지) — 발송 잡 테이블 `t_push_job`(선택) 신설 가능.
- 폐지된 `ROLE_MANAGER_MATCHING` 메뉴/버튼 제거, 매칭 화면을 "AI 추천 검토"로 대체.

---

## 부록 A. 신규 테이블 전체 목록

| # | 테이블 | 기능 |
|---|---|---|
| 1 | `t_ai_match_run` | ① AI 추천 실행 |
| 2 | `t_member_ai_recommend` | ① 추천 결과 |
| 3 | `t_ai_score_weight` | ① 점수 가중치 |
| 4 | `t_ai_recommend_log` | ① 처리 이력 |
| 5 | `t_member_account` | ② 앱 로그인 |
| 6 | `t_member_session` | ② 세션/토큰 |
| 7 | `t_member_device` | ② 디바이스/푸시 |
| 8 | `t_member_notification` | ② 알림함 |
| 9 | `t_member_noti_setting` | ② 알림설정 |
| 10 | `t_party` | ③ 파티 마스터 |
| 11 | `t_party_participant` | ③ 참가자 N:N |
| 12 | `t_party_payment` | ③ 파티 결제 |
| 13 | `t_member_swipe` | ④ 스와이프 |
| 14 | `t_member_block` | ④ 차단/숨김 |
| 15 | `t_premium_match_schedule` | ④ 상호매칭 스케줄 |
| 16 | `t_service_policy` | ⑤ 등급 정책 |
| 17 | `t_service_policy_item` | ⑤ 정책 세부항목 |

## 부록 B. 기존 테이블 변경

| 테이블 | 변경 |
|---|---|
| `t_member` | `is_premium`, `premium_start_date`, `premium_expire_date`, `swipe_visible_yn` 컬럼 추가 / `matching_manager_seq` 읽기전용 이력화 |
| `t_member_matching` | `matching_type`에 `AI`/`PREMIUM` 값 사용(컬럼 변경 없음) |
| `t_member_meeting` | 1:1 미팅 전용으로 역할 한정 |
| 권한(`ROLE_*`) | `ROLE_MANAGER_MATCHING` 폐지, 메뉴/권한 재배치 |

## 부록 C. 공통코드 신규 그룹

`AI_REJECT_REASON`, `AI_RECOMMEND_STATUS`, `PARTY_STATUS`, `PARTY_APPLY_STATUS`, `SWIPE_ACTION`, `BLOCK_TYPE`, `SERVICE_ITEM`, `NOTI_TYPE`.
