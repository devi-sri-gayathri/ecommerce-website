<?php
session_start();

include '../includes/db.php';

if (!isset($_SESSION['cart'])) {
    $_SESSION['cart'] = [];
}

if (isset($_POST['add_to_cart'])) {

    $product_id = $_POST['product_id'];

    $_SESSION['cart'][] = $product_id;
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Cart</title>

    <style>
        body{
            font-family:Arial;
        }

        .cart-item{
            border:1px solid #ccc;
            padding:15px;
            margin:20px;
            width:300px;
        }

        img{
            width:150px;
            height:150px;
            object-fit:cover;
        }
    </style>
</head>

<body>

<h1>Your Cart</h1>

<?php

if (empty($_SESSION['cart'])) {

    echo "<h3>Cart is Empty</h3>";

}
else {

foreach ($_SESSION['cart'] as $id) {

$query = "SELECT * FROM products WHERE id='$id'";

$result = mysqli_query($conn, $query);

$product = mysqli_fetch_assoc($result);

?>

<div class="cart-item">

    <img src="../images/<?php echo $product['image']; ?>">

    <h3><?php echo $product['product_name']; ?></h3>

    <p>Price: ₹<?php echo $product['price']; ?></p>

</div>

<?php
}
}
?>

</body>
</html>