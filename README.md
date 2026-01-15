<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hardware Collection</title>
<style>
    body{
        margin:0;
        font-family:Arial, sans-serif;
        background:#f7f7f7;
    }
    header{
        background:#222;
        color:white;
        padding:15px 30px;
        font-size:22px;
        font-weight:bold;
    }
    .container{
        display:flex;
        padding:20px;
        gap:20px;
    }
    .sidebar{
        width:220px;
        background:white;
        padding:15px;
        border-radius:6px;
        height:fit-content;
        box-shadow:0 0 6px rgba(0,0,0,0.1);
    }
    .sidebar h3{
        font-size:18px;
        margin-bottom:10px;
    }
    .sidebar ul{
        list-style:none;
        padding:0;
        margin:0;
    }
    .sidebar ul li{
        padding:7px 0;
        border-bottom:1px solid #eee;
        font-size:14px;
    }
    .content{
        flex:1;
    }
    .topbar{
        display:flex;
        justify-content:space-between;
        align-items:center;
        margin-bottom:15px;
    }
    .products{
        display:grid;
        grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
        gap:15px;
    }
    .card{
        background:white;
        padding:10px;
        border-radius:6px;
        box-shadow:0 0 6px rgba(0,0,0,0.08);
        display:flex;
        flex-direction:column;
        gap:10px;
    }
    .image-placeholder{
        width:100%;
        height:150px;
        background:#e0e0e0;
        border-radius:4px;
    }
    .title-placeholder{
        width:80%;
        height:14px;
        background:#d0d0d0;
        border-radius:4px;
    }
    .price-placeholder{
        width:40%;
        height:14px;
        background:#c0c0c0;
        border-radius:4px;
    }
    .pagination{
        display:flex;
        gap:10px;
        justify-content:center;
        margin:25px 0;
    }
    .pagination button{
        padding:8px 14px;
        border:none;
        background:#222;
        color:white;
        border-radius:4px;
        cursor:pointer;
    }
</style>
</head>
<body>

<header>Paras Hardware</header>

<div class="container">

    <div class="sidebar">
        <h3>Filters</h3>
        <ul>
            <li>Category 1</li>
            <li>Category 2</li>
            <li>Category 3</li>
            <li>Category 4</li>
        </ul>
    </div>

    <div class="content">
        <div class="topbar">
            <div>Showing 1-20 items</div>
            <div>Sort: Featured ▼</div>
        </div>

        <div class="products">
            <!-- Repeatable Product Cards -->
            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>

            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>

            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>

            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>

            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>

            <div class="card">
                <div class="image-placeholder"></div>
                <div class="title-placeholder"></div>
                <div class="price-placeholder"></div>
            </div>
        </div>

        <div class="pagination">
            <button>Prev</button>
            <button>1</button>
            <button>2</button>
            <button>Next</button>
        </div>

    </div>

</div>

</body>
</html>
