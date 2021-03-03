1.iOS
 swipe screen up:
public void swipescreenup(AppiumDriver<MobileElement> driver){
JavascriptExecutor js=(JavascriptExecutor) driver;
HashMap<String,String> obj=new HashMap<>();
obj.put("direction","up");
js.executeScript("mobile:swipe",scrollObject);
}
 swipe Element:
public void swipeElement(AppiumDriver<MobileElement> driver,MobileElement element,String direction){
JavascriptExecutor js=(JavascriptExecutor) driver;
HashMap<String,String> obj=new HashMap<>();
obj.put("direction",direction);
obj.put("element",((RemoteWebElement)element).getId());
js.executeScript("mobile:swipe",scrollObject);
}
IsElementPresent:
public void isElementPresent(AppiumDriver<MobileElement> driver,By by, long timeout){

}