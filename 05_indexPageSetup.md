<?php
include 'includes/db.php';

$query = "SELECT * FROM products";
$result = mysqli_query($conn, $query);
?>

<!DOCTYPE html>
<html>
<head>
    <title>Online Store</title>

    <style>
        body{
            font-family: Arial;
            margin:0;
            padding:0;
        }

        .header{
            background:#0d1b2a;
            color:white;
            padding:20px;
            display:flex;
            justify-content:space-between;
            align-items:center;
        }

        .products{
            display:flex;
            gap:20px;
            padding:20px;
            flex-wrap:wrap;
        }

        .card{
            border:1px solid #ccc;
            padding:15px;
            width:220px;
            text-align:center;
        }

        img{
            width:200px;
            height:200px;
            object-fit:cover;
        }

        button{
            background:green;
            color:white;
            border:none;
            padding:10px;
            cursor:pointer;
        }

        a{
            color:white;
            text-decoration:none;
            margin-left:15px;
        }
    </style>
</head>

<body>

<div class="header">
    <h1>Welcome to Our Store</h1>

    <div>
        <a href="pages/cart.php">Cart</a>
    </div>
</div>

<div class="products">

<?php while($product = mysqli_fetch_assoc($result)) { ?>

<div class="card">

    <img src="images/<?php echo $product['image']; ?>">

    <h3><?php echo $product['product_name']; ?></h3>

    <p>₹<?php echo $product['price']; ?></p>

    <form action="pages/cart.php" method="POST">

        <input type="hidden" 
               name="product_id" 
               value="<?php echo $product['id']; ?>">

        <button type="submit" name="add_to_cart">
            Add to Cart
        </button>

    </form>

</div>

<?php } ?>

</div>

</body>
</html>