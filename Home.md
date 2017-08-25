1.关于滚动条：
   `<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
		.outElem{
			height: 100px;
			width: 200px;
			overflow: hidden;
		}
		.inElem{
			overflow-y:scroll; 
			overflow-x:hidden;
			width: 210px;
			height: 100%;
		}
	</style>
</head>
<body>
	<div class="outElem">
		<ul class="inElem">
			<li>1111</li>
			<li>222</li>
			<li>3333</li>
			<li>4444</li>
			<li>555</li>
			<li>6666</li>
			<li>6666</li>
			<li>6666</li>
			<li>6666</li>
			<li>6666</li>
		</ul>
	</div>
</body>
</html>
`