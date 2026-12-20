
let cart = [];

function addToCart(name, price) {
    cart.push({ name, price });
    updateCart();
    alert(name + " added to cart!");
}

function updateCart() {
    let total = 0;

    cart.forEach(item => {
        total += item.price;
    });

    const count = document.getElementById("cart-count");
    const totalElement = document.getElementById("cart-total");

    if (count) count.textContent = cart.length;
    if (totalElement) totalElement.textContent = "₹" + total;
}

function orderWhatsApp() {
    if (cart.length === 0) {
        alert("Please add shoes to your cart first!");
        return;
    }

    const phone = "91XXXXXXXXXX";
    let message = "Hello, I want to order:\n";

    cart.forEach(item => {
        message += item.name + " - ₹" + item.price + "\n";
    });

    const total = cart.reduce((sum, item) => sum + item.price, 0);
    message += "Total: ₹" + total;

    window.open(
        "https://wa.me/" + phone + "?text=" + encodeURIComponent(message),
        "_blank"
    );
}
