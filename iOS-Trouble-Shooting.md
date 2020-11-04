# iOS Trouble Shooting
[`@woongs`](https://github.com/chelwoong), [`@kyungpyoda`](https://github.com/kyungpyoda) 의 문제 해결 과정 기록입니다.

---

## Week 1

### ??
- 

---

## Week 2

### Autolayout

- 문제
 : 아래 그림과 같은 레이아웃을 원했으나 원하는 대로 나오지 않음

<p style="text-align: center">
    <img src="https://i.imgur.com/ZgmI4Hz.png" width = "40%" />

</p>

- 상황
 : 두 view 사이의 관계를 맺으면 레이아웃이 제대로 잡히질 않음
    - `estimated Size`: automatic or custom
    - `view1`: 
        - view1.leadting == contentView
        - view1.trailing >= view2.leading + constants
    - `view2`:
        - view2.trailing == contentView
        - view2.width == 120 or 
          contentView.width * 0.3 or

<p>
<img src="https://i.imgur.com/f1Z5Bzc.png" width = "40%" />
<img src="https://i.imgur.com/PF8y6C6.png" width = "40%" />
</p>





- 추측원인
 :collectionView의 estimated size가 automatic으로 되어있을 때 셀이 크기를 자동으로 계산하면서 레이아웃을 제대로 잡지 못하는 듯함. 

- 해결
    - collectionView Cell에서 `override func systemLayoutSizeFitting` 를 구현해서 직접 원하는 사이즈를 계산해준다.
    - 파라미터로 넘어오는 `targetSize`는 delegate에서 설정해준 크기 대로 넘어온다.
    - estimatedSize 가 설정되어 있을 때 실제 사이즈를 어느 타이밍에 잡는지 좀 더 공부가 필요하다. delegate 에서 size를 조절해줘도 이후 제약에 따라 변하는 걸 보면 재조정이 들어갈텐데... 이것과 systemLayoutSizeFitting의 관계에 대해 공부가 필요하다.
    - <img src="https://i.imgur.com/TN1DTLZ.png" width = "40%" />



---

## Week 3
### 