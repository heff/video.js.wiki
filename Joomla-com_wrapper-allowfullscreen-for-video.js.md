-Go to (in joomla files on your host):<br>
## components\com_wrapper\views\wrapper\tmpl\default.php<br>
-Edit the file default.php<br>
-And in the line:<br>
## < iframe <?php echo $this->wrapper->load; ?><br>
-add:<br>
## allowFullScreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"<br>
<br>
I had this problem myself so i posted here for eveyone else to see.<br>
Thanks video.js<br>
Thanks Joomla<br>
<br>
This post is about allowfullscreen on Joomla 3 Iframe Wrapper component (com_wrapper).
