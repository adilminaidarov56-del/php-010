
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Поиск минимального и максимального элементов</title>
    <style>
        body {
            font-family: Arial;
            background: #f0f2f5;
            padding: 20px;
        }
        .container {
            width: 80%;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }
        h1 {
            text-align: center;
        }
        pre {
            background: #eeeeee;
            padding: 15px;
            border-radius: 5px;
        }
    </style>
</head>
<body>

<div class="container">

<h1>Поиск min и max в массиве</h1>

<?php

$array = [1, 0, 6, 9, 4, 5, 2, 3, 8, 7];

echo "<h3>Исходный массив:</h3>";
echo "<pre>";
print_r($array);
echo "</pre>";

$min = $array[0];
$max = $array[0];

$min_index = 0;
$max_index = 0;

foreach ($array as $key => $value) {

    if ($min > $value) {
        $min = $value;
        $min_index = $key;
    }

    if ($max < $value) {
        $max = $value;
        $max_index = $key;
    }
}

echo "<h3>Минимальный и максимальный элементы:</h3>";

echo "Минимальный элемент: " . $min . "<br>";
echo "<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Поиск минимального и максимального элементов</title>
    <style>
        body {
            font-family: Arial;
            background: #f0f2f5;
            padding: 20px;
        }
        .container {
            width: 80%;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }
        h1 {
            text-align: center;
        }
        pre {
            background: #eeeeee;
            padding: 15px;
            border-radius: 5px;
        }
    </style>
</head>
<body>

<div class="container">

<h1>Поиск min и max в массиве</h1>

<?php

$array = [1, 0, 6, 9, 4, 5, 2, 3, 8, 7];

echo "<h3>Исходный массив:</h3>";
echo "<pre>";
print_r($array);
echo "</pre>";

$min = $array[0];
$max = $array[0];

$min_index = 0;
$max_index = 0;

foreach ($array as $key => $value) {

    if ($min > $value) {
        $min = $value;
        $min_index = $key;
    }

    if ($max < $value) {
        $max = $value;
        $max_index = $key;
    }
}

echo "<h3>Минимальный и максимальный элементы:</h3>";

echo "Минимальный элемент: " . $min . "<br>";
echo "Индекс минимального элемента: " . $min_index . "<br>";

echo "Максимальный элемент: " . $max . "<br>";
echo "Индекс максимального элемента: " . $max_index . "<br>";

$temp = $array[$min_index];
$array[$min_index] = $array[$max_index];
$array[$max_index] = $temp;

echo "<h3>Массив после обмена:</h3>";

echo "<pre>";
print_r($array);
echo "</pre>";

?>

</div>

</body>
</html>
: " . $min_index . "<br>";

echo "Максимальный элемент: " . $max . "<br>";
echo "Индекс максимального элемента: " . $max_index . "<br>";

$temp = $array[$min_index];
$array[$min_index] = $array[$max_index];
$array[$max_index] = $temp;

echo "<h3>Массив после обмена:</h3>";

echo "<pre>";
print_r($array);
echo "</pre>";

?>

</div>

</body>
</html>
