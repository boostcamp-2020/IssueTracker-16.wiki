|일자|작성자|요약|
|---|---|---|
|2020/11/04 02:16|시경덕|`sequelize.findByPk()` 사용 간 오류 해결|

- ```js
  Model.findByPk(pk, {
    where: {
      isDeleted: false,
    },
  });
  ```
  위와 같이 사용하는 경우 실제로 호출되는 쿼리에서 `isDeleted` 조건을 무시
- `pk` 조건 외 다른 조건이 필요한 경우 다음과 같이 `findOne()` 메소드를 사용해야 의도한 조건을 충족하는 데이터를 가져올 수 있음
  ```js
  Model.findOne({ 
    where: {
      pk, 
      isDeleted: false 
    },
  });
  ```

|일자|작성자|요약|
|---|---|---|
|2020/11/04 02:46|시경덕|`include` 옵션을 통한 `LEFT OUTER JOIN`|

- `include`를 통해 조인할 모델을 감싸는 객체에 `require` 옵션을 `false`로 설정할 경우, `LEFT OUTER JOIN` 으로 작동
- `include`를 통해 조인할 모델을 감싸는 객체에 `require` 옵션을 `true`로 설정할 경우, `INNER JOIN` 으로 작동
- `require` 옵션의 `default` 값은 where 조건이 있을 경우 `true`, 그렇지 않을 경우 `false`
- [참고링크][ref-link-01]에서 `Params` 항목 내 `options.include[].required` 참고

[ref-link-01]:https://sequelize.org/master/class/lib/model.js~Model.html#static-method-findAll

|일자|작성자|요약|
|---|---|---|
|2020/11/04 21:17|시경덕|`include`를 사용한 관계 데이터 호출 시 `as` 옵션 설정|

1. 관계를 설정할 두 `model` 클래스의 `associate()` 메소드를 통해 관계 설정
   - 관계 설정 시 옵션으로 외래키와 관계 정보를 위한 테이블 명(`through`) 등을 동일하게 설정
   ```js
   // model/issue.js
   class Issue extends Model {
      ...
      static associate({ Issue, User }) {
        Issue.belongsToMany(User, {
          foreignKey: 'issue_num',
          through: 'assignments', // 두 관계를 표현할 테이블 명을 동일하게 설정
          timestamps: false,
        });
      }
   }
   
   // model/user.js
   class User extends Model {
      ...
      static associate({ User, Issue }) {
        User.belongsToMany(Issue, {
          foreignKey: 'user_num',
          through: 'assignments', // 두 관계를 표현할 테이블 명을 동일하게 설정
          timestamps: false,
        });
      }
   }
   ```
1. `model`을 통해 데이터 호출 시, 관계 데이터를 참조할 `property` 명을 `as` 옵션으로 설정
   ```js
   Issue.findAll({
     include: [
       {
         model: User,
         as: 'assignees', // issue['assignees'] 로 User 데이터 참조
       },
     ]
   });
   ```
1. 데이터를 호출한 `model` 클래스의 관계 설정 옵션에서, 데이터를 호출할 때 사용한 `as` 옵션을 동일한 값으로 추가
   ```js
   // model/issue.js
   class Issue extends Model {
      ...
      static associate({ Issue, User }) {
        Issue.belongsToMany(User, {
          ...
          as: 'assignees', // include 시 설정한 as 옵션 값과 동일하게 설정
        });
      }
   }
   ```
