We started the unit testing with the Utils package, because at first that seemed like the most "unit testable". Turned out it is not as straight forward as we expected.

# DeviceUtils
@robnn and @Razgore

We made unit tests for 4 methods in the DeviceUtils class. We encountered a few problems during testing the class:

* There were some problems with the screenSize method, because the method is not returning the value, just putting the testable things in a method scoped object.
* The getActionBarheight method cannot tested if the branch is true, because we cant mock the method scoped TypedValue object, or make the branch true with a when.

# IconUtils 
@stahopeti

I made unit tests for three methods of the IconUtils class. The test for **getAll** was pretty straightforward, but I'm not sure that a method like this should be even tested. 

**loadCategoryIcon** was more complicated, but not too much. The method calls a **ResourceUtils** method, which expects a **Category** and a **PrintView** object as parameter. It uses some attributes of the **Category** object, nothing special. But then it calls an other method with the **PrintView** and a String object as parameter, which calls an other method with the **PrintView** objects **Context** attribute and a String object. This method makes an internal call for a method which uses the **Context** objects **Resource** object. So in order to make these calls work, I had to mock all these objects.

Mocked method calls:

`ResourceUtils.getIntegerResource(printView.getContext()`
>>
`getResourceId(context, stringResName, "integer")`
>>
`context.getResources().
getIdentifier(pVariableName, pResourcename, context.getPackageName())`

And this is the way I mocked them:


`when(testCategory.getIcon()).thenReturn("test-icon.png");`
`when(testCategory.getColor()).thenReturn(3);`
`when(testPrintView.getContext()).thenReturn(testContext);`
`when(testContext.getPackageName()).thenReturn("packagename");`
`when(testContext.getResources()).thenReturn(testResources);`
`when(testResources.getIdentifier("pvar", "integer", "packagename")).thenReturn(0);`


I started testing the **getXYZIcon** methods as well, where I came across a problem. Creating a new **IconicsDrawable** object calls its prepare method in which it assigns the mIconPaint variable a newly created object as value, and calls its setStyle method, for which i got the following exception: 

`java.lang.RuntimeException: Method setStyle in android.graphics.Paint` 

I was able to resolve this issue by adding few lines to the **build.gradle**.

`testOptions { unitTests.returnDefaultValues = true }`

This makes sure, that the test does not depend on any particular behaviour of the Android platform.
The scope of this **getXYZIcon** tests is only to check if the parameter we gave are the parameters the **XYZDrawable** constructors received, but I couldn't test all parameters, since some of them are stored in private variables without a getter.



# ResourceUtils
@KBalint1991

I tested 3 methods of the ResourceUtils class. 

For all of the test cases, i had to mock a couple of resource, using Mockito.

**Mocked classes:**

        context = Mockito.mock(Context.class);
        resources = Mockito.mock(Resources.class);
        assetManager = Mockito.mock(AssetManager.class);

The first method i was testing was the **getRandomColor** method, where I had to come up with an idea, how to test random or at least pseudo random behaviour. I decided, that i will close out the randomness, and test, whether the method works correctly, with only one option to return. As the called method contains a chain of calls, i had to define some things first of all:

        when(context.getResources()).thenReturn(resources);
        when(resources.getIntArray(app.outlay.R.array.categoryColors)).thenReturn(colorArray);

In the end I veryfied all of the calls, as I did in all of the other tests.

After this test i tested the **getIntegerResource** and the **getStringResource** method, where I also checked, if the method fails, if the given Context parameter is null, and it worked as expected. The **try catch block** in the called function seems a little bit useless, as the only way it throws exception is, when the Context null is.