# New-Registration
package automationC1;

import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class TestJava {

	public static void main(String[] args) 
	{
WebDriver driver = new ChromeDriver();
driver.get("https://sahab.stg.gov.bh/ELP_Th/Login");
driver.manage().window().maximize();
WebDriverWait wait1 = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement AccountType = wait1.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//div[contains(@class, 'company-box-white')]")));
//New Company Registration
// WebElement AccountType = driver.findElement(By.xpath("//div[contains(@class, 'company-box-white')]"));
AccountType.click();
// Click the dropdown to open it
//driver.findElement(By.xpath("//div[contains(@class, 'dropdown-display')]")).click();
// Wait and click on an option
	}

}
