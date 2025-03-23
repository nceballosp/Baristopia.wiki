### 1. Generar documento con detalles de la orden:

### 2. Filtrar los productos por nombre:
Esta funcionalidad esta implementada en los archivos `ProductController` e `index.blade.php`.

- ProductController: Lineas 18-24.

```
$searchQuery = $request->input('search');

if ($searchQuery)
{
    $query = '%'.$searchQuery.'%';
    $viewData['products'] = Product::whereLike('name', $query)->get();
}
```

- index.blade.php (product): Lineas 5-10

```
<div>
  <form method = "GET" action="" >
  <input type="text" class="form-control mb-2" placeholder="Search Product" name="search"/>
  <input type="submit" class="btn btn-primary" value="Send" />
  </form>
</div>
```

### 3. Filtrar los productos por numero de compras:


### 4. Botón para recomendarle un producto random al usuario: 

