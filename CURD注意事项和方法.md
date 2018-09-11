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
