# selenium
selenium final project for automation
"""
Selenium WebDriver Automation Tests
Website: The Internet Herokuapp (https://the-internet.herokuapp.com)
Author: [Your Name]
"""

import unittest
import time
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import Select
from selenium.common.exceptions import NoAlertPresentException

class HerokuAppTests(unittest.TestCase):

    def setUp(self):
        """Set up ChromeDriver before each test."""
        options = webdriver.ChromeOptions()
        # options.add_argument("--headless")  # Uncomment to run headless
        self.driver = webdriver.Chrome(options=options)
        self.driver.maximize_window()
        self.wait = WebDriverWait(self.driver, 10)
        self.base_url = "https://the-internet.herokuapp.com"

    def tearDown(self):
        """Close browser after each test."""
        self.driver.quit()

    # ─────────────────────────────────────────────────────────────
    # TC001 – Positive: Valid Login
    # ─────────────────────────────────────────────────────────────
    def test_TC001_valid_login(self):
        """Verify that a valid username/password logs in successfully."""
        self.driver.get(f"{self.base_url}/login")
        self.wait.until(EC.presence_of_element_located((By.ID, "username")))

        self.driver.find_element(By.ID, "username").send_keys("tomsmith")
        self.driver.find_element(By.ID, "password").send_keys("SuperSecretPassword!")
        self.driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

        success_msg = self.wait.until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "#flash.success"))
        )
        self.assertIn("You logged into a secure area", success_msg.text)
        print("TC001 PASSED: Valid login successful")

    # ─────────────────────────────────────────────────────────────
    # TC002 – Negative: Invalid Login
    # ─────────────────────────────────────────────────────────────
    def test_TC002_invalid_login(self):
        """Verify that an invalid password shows an error message."""
        self.driver.get(f"{self.base_url}/login")
        self.wait.until(EC.presence_of_element_located((By.ID, "username")))

        self.driver.find_element(By.ID, "username").send_keys("tomsmith")
        self.driver.find_element(By.ID, "password").send_keys("WrongPassword")
        self.driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

        error_msg = self.wait.until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "#flash.error"))
        )
        self.assertIn("Your password is invalid", error_msg.text)
        print("TC002 PASSED: Invalid login shows correct error")

    # ─────────────────────────────────────────────────────────────
    # TC003 – Positive: Logout
    # ─────────────────────────────────────────────────────────────
    def test_TC003_logout(self):
        """Verify that a logged-in user can log out successfully."""
        self.driver.get(f"{self.base_url}/login")
        self.wait.until(EC.presence_of_element_located((By.ID, "username")))

        self.driver.find_element(By.ID, "username").send_keys("tomsmith")
        self.driver.find_element(By.ID, "password").send_keys("SuperSecretPassword!")
        self.driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

        # Wait for secure page to load, then find logout link by href
        self.wait.until(EC.url_contains("/secure"))
        logout_btn = self.wait.until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, "a[href='/logout']"))
        )
        logout_btn.click()

        flash_msg = self.wait.until(
            EC.presence_of_element_located((By.ID, "flash"))
        )
        self.assertIn("You logged out", flash_msg.text)
        print("TC003 PASSED: Logout successful")

    # ─────────────────────────────────────────────────────────────
    # TC004 – Positive: Checkbox Interaction
    # ─────────────────────────────────────────────────────────────
    def test_TC004_checkbox(self):
        """Verify that checkboxes can be checked and unchecked."""
        self.driver.get(f"{self.base_url}/checkboxes")
        self.wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, "form#checkboxes")))

        checkboxes = self.driver.find_elements(By.CSS_SELECTOR, "input[type='checkbox']")
        self.assertEqual(len(checkboxes), 2, "Expected 2 checkboxes on page")

        # Check the first checkbox
        if not checkboxes[0].is_selected():
            checkboxes[0].click()
        self.assertTrue(checkboxes[0].is_selected(), "Checkbox 1 should be checked")

        # Uncheck the second checkbox
        if checkboxes[1].is_selected():
            checkboxes[1].click()
        self.assertFalse(checkboxes[1].is_selected(), "Checkbox 2 should be unchecked")

        print("TC004 PASSED: Checkbox interactions work correctly")

    # ─────────────────────────────────────────────────────────────
    # TC005 – Positive: Dropdown Selection
    # ─────────────────────────────────────────────────────────────
    def test_TC005_dropdown(self):
        """Verify that a dropdown option can be selected."""
        self.driver.get(f"{self.base_url}/dropdown")
        self.wait.until(EC.presence_of_element_located((By.ID, "dropdown")))

        select = Select(self.driver.find_element(By.ID, "dropdown"))
        select.select_by_visible_text("Option 1")
        self.assertEqual(select.first_selected_option.text, "Option 1")

        select.select_by_visible_text("Option 2")
        self.assertEqual(select.first_selected_option.text, "Option 2")

        print("TC005 PASSED: Dropdown selection works correctly")

    # ─────────────────────────────────────────────────────────────
    # TC006 – Positive: Dynamic Loading (Element appears after wait)
    # ─────────────────────────────────────────────────────────────
    def test_TC006_dynamic_loading(self):
        """Verify that dynamically loaded content appears after clicking Start."""
        self.driver.get(f"{self.base_url}/dynamic_loading/1")
        self.wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, "div#start button")))

        self.driver.find_element(By.CSS_SELECTOR, "div#start button").click()

        finish_text = self.wait.until(
            EC.visibility_of_element_located((By.CSS_SELECTOR, "div#finish h4"))
        )
        self.assertEqual(finish_text.text, "Hello World!")
        print("TC006 PASSED: Dynamic loading content displayed correctly")

    # ─────────────────────────────────────────────────────────────
    # TC007 – Negative: Empty Login Fields
    # ─────────────────────────────────────────────────────────────
    def test_TC007_empty_login(self):
        """Verify that submitting empty login fields shows an error."""
        self.driver.get(f"{self.base_url}/login")
        self.wait.until(EC.presence_of_element_located((By.ID, "username")))

        self.driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

        error_msg = self.wait.until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "#flash.error"))
        )
        self.assertTrue(len(error_msg.text) > 0, "Error message should appear for empty fields")
        print("TC007 PASSED: Empty login fields show error")

    # ─────────────────────────────────────────────────────────────
    # TC008 – Validation: Page Title and Navigation
    # ─────────────────────────────────────────────────────────────
    def test_TC008_homepage_navigation(self):
        """Verify the homepage loads and key navigation links are present."""
        self.driver.get(self.base_url)
        self.wait.until(EC.presence_of_element_located((By.TAG_NAME, "h1")))

        title = self.driver.find_element(By.TAG_NAME, "h1").text
        self.assertIn("Welcome", title)

        links = self.driver.find_elements(By.CSS_SELECTOR, "ul li a")
        link_texts = [link.text for link in links]

        self.assertIn("Form Authentication", link_texts)
        self.assertIn("Checkboxes", link_texts)
        self.assertIn("Dropdown", link_texts)
        print("TC008 PASSED: Homepage loaded and key navigation links are present")


if __name__ == "__main__":
    unittest.main(verbosity=2)
    this is my final project which can handle web page auomation.
