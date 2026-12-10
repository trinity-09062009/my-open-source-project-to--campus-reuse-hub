
const products = [
    {
        name: "Engineering Books",
        condition: "Good",
        price: 250,
        icon: "📚"
    },
    {
        name: "Headphones",
        condition: "Excellent",
        price: 400,
        icon: "🎧"
    },
    {
        name: "College Bag",
        condition: "Good",
        price: 200,
        icon: "🎒"
    }
];

const productContainer = document.getElementById("products");
const searchInput = document.getElementById("search");
const itemsCount = document.getElementById("itemsCount");

function displayProducts(items) {
    productContainer.innerHTML = "";

    items.forEach(product => {
        const card = document.createElement("div");
        card.className = "product";

        const image = document.createElement("div");
        image.className = "product-image";
        image.textContent = product.icon;

        const name = document.createElement("h3");
        name.textContent = product.name;

        const condition = document.createElement("p");
        condition.textContent = "Condition: " + product.condition;

        const price = document.createElement("strong");
        price.textContent = "₹" + product.price;

        card.append(image, name, condition, price);
        productContainer.appendChild(card);
    });

    itemsCount.textContent = products.length;
}

searchInput.addEventListener("input", function () {
    const searchText = searchInput.value.toLowerCase();

    const filteredProducts = products.filter(product =>
        product.name.toLowerCase().includes(searchText)
    );

    displayProducts(filteredProducts);
});

displayProducts(products);
