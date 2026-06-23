<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>gender ratio</title>

    <style>
    body {
        font-family: Arial, sans-serif;
        background-color: #f4f4f4;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        margin: 0;
    }

    form {
        background-color: white;
        padding: 25px;
        border-radius: 10px;
        box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        width: 250px;
    }

    form > label {
        font-size: 20px;
        font-weight: bold;
        display: block;
        margin-bottom: 15px;
        text-transform: capitalize;
    }

    input[type="radio"] {
        margin-right: 8px;
    }

    label[for="male"],
    label[for="female"] {
        font-size: 16px;
    }

    input[type="submit"] {
        margin-top: 15px;
        width: 100%;
        padding: 10px;
        border: none;
        border-radius: 5px;
        background-color: #007bff;
        color: white;
        font-size: 16px;
        cursor: pointer;
    }

    input[type="submit"]:hover {
        background-color: #0056b3;
    }
</style>

</head>
<body>
    <form>
    <label>gender</label>
    <br>
    <input type="radio" name="gender" id="male" value="male" required> 
    <label for="male">male</label> 
<br>
    <input type="radio" name="gender" id="female" value="female" required>
    <label for="female">female</label>
    <br>
    <input type="submit" name="gender" id="submit">
    </form>
</body>
</html>
