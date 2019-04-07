![](https://user-images.githubusercontent.com/32081078/55685081-4be3ec80-598d-11e9-8e0c-f19b914bed27.png)

![](https://user-images.githubusercontent.com/32081078/55685091-5aca9f00-598d-11e9-8511-cc703656032d.png)

* Products.jsp에서 Product Detail Page로 이동하기 위한 이미지 추가 후
* 이미지 클릭시 Product에 맞는 /eStore/viewProduct/{productid}로 url을 걸어놓고
* ProductController.java에서 /viewProduct/{productId}로 request가 들어오면
* {Id}에 맞는 Product를 DB에서 찾아서 model에 Attribute(추가)해서 viewProduct로 리턴해주면
* tiles에서 viewProduct.jsp로 이동하여 Product Detail Page를 보여준다