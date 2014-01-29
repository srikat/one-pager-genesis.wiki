Welcome to the one-pager-genesis wiki!

## FAQ

### How to make Portfolio featured images link to CPT single page rather than having it open in a lightbox?

In functions.php replace

    $image = '<div class="portfolio-image"><a rel="prettyPhoto[pp_gal]" href="' . genesis_get_image( array('format' => 'url') ) . '">' . genesis_get_image( array('format' => 'html', 'size' => 'portfolio') ) . '</a></div> ';

with

    $image = '<div class="portfolio-image"><a rel="bookmark" href="' . apply_filters( 'the_permalink', get_permalink() ) . '">' . genesis_get_image( array('format' => 'html', 'size' => 'portfolio') ) . '</a></div> ';

### I want to use inner pages as well. But the nav menu links do not work. Can I use a different menu on inner pages?

Yes. Follow [http://sridharkatakam.com/replace-header-right-widget-area-conditionally-genesis/](http://sridharkatakam.com/replace-header-right-widget-area-conditionally-genesis/).