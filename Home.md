Welcome to the one-pager-genesis wiki!

## FAQ

### How to make Portfolio featured images link to CPT single page rather than having it open in a lightbox?

In functions.php replace

    $image = '<div class="portfolio-image"><a rel="prettyPhoto[pp_gal]" href="' . genesis_get_image( array('format' => 'url') ) . '">' . genesis_get_image( array('format' => 'html', 'size' => 'portfolio') ) . '</a></div> ';

with

    $image = '<div class="portfolio-image"><a rel="bookmark" href="' . apply_filters( 'the_permalink', get_permalink() ) . '">' . genesis_get_image( array('format' => 'html', 'size' => 'portfolio') ) . '</a></div> ';

### I want to use inner pages as well. But the nav menu links do not work. Can I use a different menu on inner pages?

Yes. Follow [http://sridharkatakam.com/replace-header-right-widget-area-conditionally-genesis/](http://sridharkatakam.com/replace-header-right-widget-area-conditionally-genesis/).

### How can I display excerpts below Portfolio images?

In front-page.php, change

    <?php echo do_shortcode('[display-posts post_type="portfolio" image_size="portfolio" posts_per_page="6" wrapper="div"]'); ?>

to

    <?php echo do_shortcode('[display-posts post_type="portfolio" image_size="portfolio" posts_per_page="6" wrapper="div" include_excerpt="true"]'); ?>

Source: https://github.com/billerickson/display-posts-shortcode/wiki