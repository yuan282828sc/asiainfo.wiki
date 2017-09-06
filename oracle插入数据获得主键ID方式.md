 先点击编辑再来看：
<selectKey keyProperty="busOppId" order="BEFORE" resultType="java.lang.String">
			select seq_business_opportunity.nextval from dual
		</selectKey>

 