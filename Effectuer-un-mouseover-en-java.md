# Effectuer un mouseover en Java

Pour déclencher une fonction mouseover (déclencher une action en survolant un élément avec la souris, utilisé notamment dans les menus déroulants/en cascade), il faut enchainer toutes les actions dans une même opération.

Dans le cas d'un menu en cascade, on veut d'abord survoler une entrée du menu pour afficher des sous-menus puis cliquer sur un de ces sous-menus : 

```java
Actions action = new Actions(webdriver);
WebElement we = webdriver.findElement(By.xpath("html/body/div[13]/ul/li[4]/a"));
action.moveToElement(we).moveToElement(webdriver.findElement(By.xpath("/expression-here"))).click().build().perform();
```

Dans certains cas (si le sous-menu sur lequel on veut cliquer n'est pas considéré visible avant de survoler l'autre entrée par exemple), il faut d'abord faire un perform() après le moveToElement(we) et ensuite cliquer sur le sous-menu : 

```java
Actions builder = new Actions(driver);
builder.moveToElement(hoverElement).perform();
By locator = By.id("clickElementID");
driver.click(locator);
```

[Source.](https://stackoverflow.com/questions/17293914/how-to-perform-mouseover-function-in-selenium-webdriver-using-java#17294390)