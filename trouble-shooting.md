|일자|작성자|요약|
|---|---|---|
|2020/11/04 02:16|시경덕|`sequelize.findByPk()` 사용 간 오류 해결|

- `sequelize.findByPk(pk, { isDeleted: false })`를 사용하는 경우 실제로 호출되는 쿼리에서 `isDeleted` 조건이 무시됨.
- `pk` 조건 외 다른 조건이 필요한 경우 `sequelize.findOne({ pk, isDeleted: false })`를 사용해야 의도한 조건을 충족하는 데이터를 가져올 수 있음.

|일자|작성자|요약|
|---|---|---|
|2020/11/04 02:46|시경덕|`include` 옵션을 통한 `join` 간 오류 해결|

- 
- [참고링크][ref-link-01]에서 `Params` 항목 내 `options.include[].required` 참고

[ref-link-01]:https://sequelize.org/master/class/lib/model.js~Model.html#static-method-findAll