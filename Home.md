### Welcome Bootstrap
## What is Bootstrap?
* Bootstrap is the Most popular Frontend Framework.
* Use to build **Responsive** **_Mobile First_** Web Page and Web Applications.
## Why Bootstrap?
* Increase Development Speed.
* Asure Responsiveness.
* Large Community.
* Customizable.
## Components: 
![image](https://user-images.githubusercontent.com/76863411/163864158-bc695d1c-c3aa-4017-a0d4-caae7f1f9d39.png)

## Installation
* Normal Downloading.
* Using CDN.
* Using npm.
## Grid System
  _container, row, column_

***
## Code 

````
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <link rel="stylesheet" href="css/bootstrap.css">
    <style>
        [class*="col"] {
            padding: 1rem;
            background-color: #bd6e15;
            border: 2px solid #fff;
            color: #fff;
        }

        .child {
            background-color: #4766ee;
        }
    </style>
</head>

<body>
    <div class="container border">
        <div class="row">
            <div class="col-lg-8 col-md-6">Col 1</div>
            <div class="col-lg-4 col-md-6">Col 2</div>
        </div>
    </div>
    <div class="container my-5">
        <div class="row">
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
            <div class="col-xxl-1 col-xl-2 col-lg-3 col-md-4 col-sm-6 col-xs-12">col-xxl-1 col-xl-2 col-lg-3 col-md-4
                col-sm-6 col-xs-12</div>
        </div>
    </div>
    <div class="container border">
        <div class="row align-items-end " style="height: 500px;">
            <div class="col">
                One of three columns
            </div>
            <div class="col">
                One of three columns
            </div>
            <div class="col">
                One of three columns
            </div>
        </div>

        <div class="container">
            <div class="row justify-content-center">
                <div class="col-2">1</div>
                <div class="col-2">2</div>
            </div>
        </div>
        <h2 class="text-center my-5">Gutter</h2>

        <div class="container my-5 ">
            <div class="row gx-1 gy-5">
                <div class="col-6">
                    <div class="child">1</div>
                </div>
                <div class="col-6">
                    <div class="child">2</div>
                </div>
                <div class="col-6">
                    <div class="child">3</div>
                </div>
                <div class="col-6">
                    <div class="child">4</div>
                </div>
            </div>
        </div>

        <script src="js/bootstrap.bundle.js"></script>
</body>

</html>```

