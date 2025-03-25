### 1. Generar documento con detalles de la orden:
Esta funcionalidad esta implementada en los archivos `PaymentController` y `pdf.blade.php`.

- PaymentController: Lineas 62-75.

```
public function pdf(string $id)
    {
    $payment = Payment::findOrFail($id);
    $order = Order::findOrFail($payment->order_id);

    $viewData = [
        'payment' => $payment,
        'order' => $order
    ];

    $pdf = Pdf::loadView('payment.pdf', compact('viewData'));

    return $pdf->download("payment_receipt_{$id}.pdf");
    }
```

- pdf.blade.php: Todo el archivo

### 2. Filtrar los productos por nombre:
Esta funcionalidad esta implementada en los archivos `ProductController` e `index.blade.php`.

- ProductController: Lineas 18-23.

```
$searchQuery = $request->input('search');

if ($searchQuery)
{
    $query = '%'.$searchQuery.'%';
    $viewData['products'] = Product::whereLike('name', $query)->get();
}
```

- index.blade.php (product): Lineas 7-8

```
<input type="text" class="form-control mb-2" placeholder="Search Product" name="search"/>
<input type="submit" class="btn btn-primary" value="Send" />
```

### 3. Ordenar los productos por precio:
Esta funcionalidad esta implementada en los archivos `ProductController` e `index.blade.php`.

- ProductController: Lineas 25-29.

```
$sortQuery = $request->input('sort');

if ($sortQuery) {
    $viewData['products'] = Product::orderBy('price', 'desc')->get();
}
```

- index.blade.php (product): Linea: 9

```
<input type="submit" class="btn" value="Sort By Price" name ="sort" id="sort"/>
```

### 4. Botón para recomendarle un producto aleatorio al usuario: 

Esta funcionalidad esta implementada en los archivos `ProductController` e `index.blade.php`.

- ProductController: Lineas 70-79.

```
 public function random(): RedirectResponse
    {
        $product = Product::inRandomOrder()->first();

        if ($product) {
            return redirect()->route('product.show', ['id' => $product->getId()]);
        }

        return redirect()->route('product.index')->with('error', 'No products available.');
    }
```

- index.blade.php (product): Linea: 12

```
<a href="{{ route('product.random') }}" id="random" class="btn">Surprise Me! 🎲</a>
```