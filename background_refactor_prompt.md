현재 프로젝트의 MuJoCo 시뮬레이션 환경을 수정해줘.

[목표]
기존 파란색 checkerboard grid 바닥을 제거하고
미니멀한 Light Gray Studio 스타일로 변경한다.

[시각적 요구사항]
- Ground plane의 checker texture 제거
- 바닥은 무늬 없는 밝은 회색
- Skybox도 유사한 밝은 회색
- 무광 재질 적용
- 바닥 반사 제거
- 로봇과 물체의 그림자 유지
- 불필요한 격자선 및 수평선 최소화

[변경 범위]
- 실제 로드되는 MJCF XML과 include 파일을 확인할 것
- asset의 texture, material 및 visual 설정을 중심으로 수정
- 기존 로봇 모델 및 URDF/MJCF 구조 유지
- 기존 바닥 geom 자체는 삭제하지 않을 것
- collision, friction, mass 등 물리 파라미터 유지
- 기존 카메라 위치, 각도, FOV 유지
- 기존 제어 및 학습 코드 유지

[검증]
- 변경한 파일과 diff를 보여줄 것
- 동일한 카메라에서 변경 전후 화면을 캡처할 것
- viewer와 offscreen RGB rendering 모두 확인할 것