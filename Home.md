Welcome to the eStore wiki!


product view에 하나의 항목을 추가하기위해, product.jsp에 

<td><a href="<c:url value="/viewProduct/${product.id}" />">
								<i class="fa fa-info-circle"></i>
						</a></td>

위 코드를 삽입하여, product view에서 i 아이콘을 생성하였습니다. 

viewproduct에 있는 product id에 대응됩니다. 

productController.java

	@RequestMapping("/viewProduct/{productId}")
	public String viewProduct(@PathVariable int productId, Model model) { // productId에 해당되는걸 조회해야

		Product product = productService.getProductById(productId); // id를 주어서 새롭게 하나의 product를조회를 함.
		model.addAttribute("product", product);

		return "viewProduct"; // viewproduct는 위에 줄 정보를 바탕으로 해서 화면을 구성해야함.

product detail page에서 grid 시스템을 사용하기 위해서 

viewproduct.jsp에 


<div class="row">
	<div class="col-md-6">
		<c:set var="imageFilename" value="/resources/images/${product.name}.jpg" /> //imageFilename변수를 생성후, /resources/images/ 경로에 product.name에 대응되는 이미지 파일을 가져오도록 함. 
		<img src="<c:url value="${imageFilename}" />" alt="image"
			style="width: 80%" />
	</div>
	
	
	<div class="col-md-6">
	<br/>
		<h3>${product.name}</h3>
		<p>${product.description}</p>
		<p>Manufacturer :${product.manufacturer}</p> // 가독성을 높이기 위해 Manufacturer을 추가
		<p>Category :${product.category}</p> // 가독성을 높이기 위해 Category을 추가
		<p>Price : ${product.price}</p>// 가독성을 높이기 위해 Price 을 추가
		
	</div>
</div>

위 코드를 삽입하여, i 아이콘을 눌러 detailpage로 넘어갔을시에, 이미지와 정보들을 한눈에 볼수 있도록 하였습니다.

