## Get started 

You have the possibility to display a view which contains one live campaign banner.
You just need to call the method  `getBannerView`.

```
import com.adictiz.box.*;

public class MainActivity extends Activity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
         View v = Box.getBannerView();
         this.addContentView(v, new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, RelativeLayout.LayoutParams.MATCH_PARENT));
	}
}

```

## Get more 
 
By default this method retrieves the first live campaign, and displays the associated banner, which is resized to fit the screen. Optionally you can set the banner width and height, and display a close button. For more informations see the classes references.

If you don't indicate a campaign ID, the campaign which starts last is selected. When two campaigns start at the same time, the campaign which terminates first is selected.

The banner is always resized proportionally to its original size, so when the banner view container is smaller than the banner, the banner is centered top horizontally in the container.