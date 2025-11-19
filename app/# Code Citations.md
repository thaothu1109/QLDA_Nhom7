# Code Citations

## License: Apache_2_0
https://github.com/VNKaiSer/TN_website/tree/9ea49735dd0bdd70d4bf40f16cbf340f06fc4070/app/Http/Controllers/FrontEnd/CategoryController.php

```
where('category_id',$data['id'])->first();
$categoryProduct = Products::where('product_status',1)
    ->where('category_id',$header->category_id)
    ->paginate($data[
```

