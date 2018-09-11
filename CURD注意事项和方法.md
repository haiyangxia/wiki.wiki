# 注意要对入参进行校验，防止参数非法
1. Insert
执行Insert语句时候如果插入的数据量较多，可以考虑使用批量插入。
在Mapper 文件中使用foreach来完成
` <insert id="insertList">`
    `insert into tb_a(`sensitive`, `status`, `creater`, `modifier`) values`
    `<foreach collection="list" item="item"  index="index" separator=",">`
      `(#{item.sensitiveWords,jdbcType=VARCHAR}, #{item.status,jdbcType=TINYINT}, #{item.creater,jdbcType=VARCHAR}, #{item.modifier,jdbcType=VARCHAR})`
    `</foreach>`
  `</insert>`
如果是单条，则直接使用Insert

***
# Update 语句
UPDATE Person SET FirstName = 'Fred' WHERE LastName = 'Wilson'
使用mybatis 插件的Example 文件时，createCriteria()后面的and 部分是 where 后面的内容，示例sql 可以写成
.andLastNameEaqualsTo('Wlison')。 SET部分的内容需要赋值到一个set对象中。
