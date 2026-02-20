# pp4-weeek3<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Responsive Recipe Card</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Google Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

    <link rel="stylesheet" href="style.css">
</head>
<body>

<section class="recipe-container">

    <article class="recipe-card">

        <img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d" alt="Pasta Dish" class="recipe-img">

        <div class="recipe-content">

            <h1>Creamy Garlic Pasta</h1>

            <p class="description">
                A delicious and creamy garlic pasta made with fresh herbs and parmesan cheese.
                Perfect for a quick dinner!
            </p>

            <div class="recipe-info">
                <span><i class="fa fa-clock"></i> Prep: 10 mins</span>
                <span><i class="fa fa-fire"></i> Cook: 20 mins</span>
                <span><i class="fa fa-hourglass"></i> Total: 30 mins</span>
                <span><i class="fa fa-users"></i> Servings: 4</span>
            </div>

            <div class="recipe-details">

                <div class="ingredients">
                    <h2>Ingredients</h2>
                    <ul>
                        <li>200g Pasta</li>
                        <li>2 tbsp Butter</li>
                        <li>4 cloves Garlic (minced)</li>
                        <li>1 cup Fresh Cream</li>
                        <li>1/2 cup Parmesan Cheese</li>
                        <li>Salt & Pepper to taste</li>
                    </ul>
                </div>

                <div class="instructions">
                    <h2>Instructions</h2>
                    <ol>
                        <li>Boil pasta according to package instructions.</li>
                        <li>Melt butter in a pan and sauté garlic.</li>
                        <li>Add cream and simmer for 5 minutes.</li>
                        <li>Mix in cooked pasta and parmesan cheese.</li>
                        <li>Season with salt & pepper and serve hot.</li>
                    </ol>
                </div>

            </div>

            <div class="extra">
                <h2>Tips</h2>
                <p>Add grilled chicken or mushrooms for extra flavor.</p>
            </div>

            <button onclick="window.print()" class="print-btn">
                <i class="fa fa-print"></i> Print Recipe
            </button>

        </div>

    </article>

</section>

</body>
</html>
