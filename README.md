<p align="center">
<a href="https://youtu.be/mg9Le6verME"><img src="https://i.ytimg.com/vi/mg9Le6verME/mqdefault.jpg" width="32.5%" alt="슛슛 히어로 플레이 영상"></a>
<a href="https://youtu.be/RF02CnU2B5o"><img src="https://i.ytimg.com/vi/RF02CnU2B5o/mqdefault.jpg" width="32.5%" alt="AI Farm 플레이 영상"></a>
<a href="https://youtu.be/5zBNPXDAhQU"><img src="https://i.ytimg.com/vi/5zBNPXDAhQU/mqdefault.jpg" width="32.5%" alt="햄스런 플레이 영상"></a>
<br>
<sub>이미지를 누르면 각 게임의 플레이 영상을 볼 수 있습니다.</sub>
</p>

### [슛슛 히어로](https://github.com/gkrrywhtk2/ShootShootHero-Portfolio)　<sub>모바일 디펜스 · 1인 개발 및 운영</sub>

몬스터는 풀에서 꺼내 쓰는데 `GetComponentsInChildren`은 매번 새 배열을 만들고 있었습니다. 중복 조회를 없애고 `ListPool`로 리스트를 재사용한 뒤, 스폰과 반환 코드도 차례로 손봤습니다. Unity 에디터에서 매 프레임 몬스터 10마리를 교체하며 측정한 프레임당 관리 메모리 할당량은 **21.4 KB에서 2.4 KB**로 줄었습니다.

[Google Play](https://play.google.com/store/apps/details?id=com.komopirates.shootshoothero&hl=ko) · [몬스터 한 마리에 배열이 세 개씩 생긴 이유](https://github.com/gkrrywhtk2/ShootShootHero-Portfolio/blob/main/Performance/MemoryOptimization.md) · [부하 테스트 결과](https://github.com/gkrrywhtk2/ShootShootHero-Portfolio/blob/main/Performance/Results.md) · [결제 후 통신이 끊긴 주문 복구](https://github.com/gkrrywhtk2/ShootShootHero-Portfolio/blob/main/Mobile/Purchases.md)

### [AI Farm](https://github.com/gkrrywhtk2/AI-Farm-Portfolio)　<sub>농장 시뮬레이션 · 4인 팀 · 팀장, 기획, 클라이언트 개발</sub>

“당근 심어줘”라고 하면 옆에 빈 밭을 찾아도 되지만, “여기에 당근 심어줘”라고 하면 그 자리에만 심어야 합니다. 이 차이는 로컬 LLM이 해석하고, 실제로 심을 칸은 Unity가 고르게 했습니다. 이렇게 역할을 나누면서 심기 명령 한 건에 필요한 모델 호출을 **3회에서 1회**로 줄였습니다.

[Steam 앞서 해보기](https://store.steampowered.com/app/4635750/AI_Farm/) · [명령 처리 과정](https://github.com/gkrrywhtk2/AI-Farm-Portfolio/blob/main/Commands.md) · [심을 칸을 고르는 C# 예제](https://github.com/gkrrywhtk2/AI-Farm-Portfolio/blob/main/Examples/PlantTarget.cs) · 2026 인디크래프트 챌린저 부문 TOP 20

### [햄스런](https://github.com/gkrrywhtk2/HamsRun-Portfolio)　<sub>러닝 액션 · 5인 팀 · 팀장, 캐릭터 조작과 애니메이션</sub>

점프와 활강에 같은 버튼을 씁니다. 활강하다가 착지한 뒤 손을 떼면, 햄스터가 발판 위에 서 있는데도 다음 점프가 안 됐습니다. 손을 뗄 때 높이가 0인 점프가 실행돼 코드상으로만 공중에 떠 있던 겁니다. 착지 후 새로 점프를 충전했을 때만 뛰도록 고쳤습니다.

[Google Play](https://play.google.com/store/apps/details?id=com.MaindiStudio.HamsRun&hl=ko) · [착지와 버튼 입력 순서](https://github.com/gkrrywhtk2/HamsRun-Portfolio/blob/main/Docs/JumpAndGlide.md) · [점프와 활강을 재현한 C# 예제](https://github.com/gkrrywhtk2/HamsRun-Portfolio/blob/main/Examples/JumpAndGlide.cs)
