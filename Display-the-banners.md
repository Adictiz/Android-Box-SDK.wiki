## Get started 

You have the possibility to display a view which contains all live campaign banners.
You just need to call the method  `getCampaignsListView`.

**example**

```

import com.adictiz.box.*;

public class MainActivity extends Activity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
        View v = Box.getCampaignsListView();
        this.addContentView(v, new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, RelativeLayout.LayoutParams.MATCH_PARENT));
	}
}
```

## Get more 

Optionally you can set the scroll container view width and height. For more informations see the classes references.

The banner is always resized proportionally to its original size. In the case of the view is too short to display all the live campaign banners, users can scroll the view.