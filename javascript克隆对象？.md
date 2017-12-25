只能使用jquery方式克隆：
function createObj(obj) {
	var newObj = {} ; 
	$.extend(newObj,obj);
	return newObj ; 
} 
