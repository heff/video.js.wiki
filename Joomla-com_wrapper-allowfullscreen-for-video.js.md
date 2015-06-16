-Go to (in joomla files on your host):
components\com_wrapper\views\wrapper\tmpl\default.php
-Edit the file default.php
-And in the line:
<iframe <?php echo $this->wrapper->load; ?>
-add:
allowFullScreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"

I had this problem myself so i posted here for eveyone else to see.
Thanks video.js
Thanks Joomla

This post is about allowfullscreen on Joomla 3 Iframe Wrapper component (com_wrapper).
