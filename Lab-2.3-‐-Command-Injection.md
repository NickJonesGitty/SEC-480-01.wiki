## Pre-Lab

**Create a new php file called grepper.php** with the following contents.

This application will allow you to **search it for dictionary items** through rockyou.txt.

```<form id="logform" method="post">
<div>Search Term: <input type="text" name="search"><div>
</select>
<div class="full-width"></br>
  <button type="submit">Search</button>
</div>
</form>
<?php
if(isset($_POST['search'])) {
  $searchterm=$_POST['search'];
  echo "<div>";
  echo "<h1>Searchterm:" . $searchterm . "</h1>";
  echo "</div>";

  echo "<pre>";
  passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
  echo "</pre>";
}
?>
```

## Injection

**You may search for a string within the rockyou.txt file.** This can be done by simply inputting the string you want to search for within the box the webpage provides:

![image](https://github.com/NickJonesGitty/SEC-480-01/assets/71137013/1bb16a1f-259e-4655-afe3-0f88c2977bab)

_**Note that the http parameters are not visible in the url, this is because we are using POST and form data to make this happen.**_


**Using a semicolon will break up the code so that the content after the semicolon is run as a command:**

![image](https://github.com/NickJonesGitty/SEC-480-01/assets/71137013/d520992b-a0ba-4f4b-bfbc-a81198dfa091)
