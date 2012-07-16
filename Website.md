## I2P Stats ##

[i2p.to stats - ipredia.i2p](http://i2p.to/frame.php?page=info&host=ipredia.i2p)

[i2p.to stats - download.ipredia.i2p](http://i2p.to/frame.php?page=info&host=download.ipredia.i2p)

[perv.i2p.to - stats](http://perv.i2p.to/stats.cgi)

## Main site ##

### Google Analytics ###

We do not want to track i2p users. Add this immediately before the closing </head> in modules/system/html.tpl.php (of course, this is not right):

    <?php if( strpos($_SERVER['HTTP_USER_AGENT'], 'MYOB') !== true ) { ?>
    <script type="text/javascript">
    
      var _gaq = _gaq || [];
      _gaq.push(['_setAccount', 'UA-#####-##']);
      _gaq.push(['_trackPageview']);
    
      (function() {
        var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
            ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
        var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
      })();
    </script>
    <?php } ?>