
# Purpose
Display a list of extension and merge points for Magento Extensions.

This list will cover extending or merging into the following MFTF objects.

# Tests
* Action Groups
* Data
* MetaData
* Pages
* Sections
* Merging
Merging occurs when a similar named parent object has more than one file/location in the codebase. I.e. if an action group with the name `test` is located in more than file then they will all be merged into one in order of dependencies for the composer.json in that module. You can perform the [actions listed for merging objects here](https://devdocs.magento.com/mftf/2.3/merging.html).

## Tests
Base Test

	<test name="AdminCreateSimpleProductTest">
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/>
			<title value="Admin should be able to create a Simple Product"/>
			<description value="Admin should be able to create a Simple Product"/>
			<severity value="CRITICAL"/>
			<testCaseId value="MAGETWO-23414"/>
			<group value="product"/>
		</annotations>
		<before>
			<createData entity="_defaultCategory" stepKey="createPreReqCategory"/>
		</before>
		<after>
			<amOnPage url="admin/admin/auth/logout/" stepKey="amOnLogoutPage"/>
			<deleteData createDataKey="createPreReqCategory" stepKey="deletePreReqCategory"/>
		</after>

		<actionGroup ref="LoginAsAdmin" stepKey="loginAsAdmin1"/>
		<actionGroup ref="FillAdminSimpleProductForm" stepKey="fillProductFieldsInAdmin">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="simpleProduct" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontCategoryPage" stepKey="assertProductInStorefront1">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontProductPage" stepKey="assertProductInStorefront2">
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
	</test>

Extension Test Merge

	<test name="AdminCreateSimpleProductTest">

		<!-- This will be added after the step "fillProductFieldsInAdmin" on line 20 in the above test. -->
		<actionGroup ref="AddMyExtensionData" stepKey="extensionField" after="fillProductFieldsInAdmin">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>


		<!-- This will be added after the step "assertProductInStorefront2" on line 28 in the above test. -->
		<actionGroup ref="AssertMyExtensionDataExists" stepKey="assertExtensionInformation" after="assertProductInStorefront2">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>
	</test>

Resultant Test

	<test name="AdminCreateSimpleProductTest">
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/>
			<title value="Admin should be able to create a Simple Product"/>
			<description value="Admin should be able to create a Simple Product"/>
			<severity value="CRITICAL"/>
			<testCaseId value="MAGETWO-23414"/>
			<group value="product"/>
		</annotations>
		<before>
			<createData entity="_defaultCategory" stepKey="createPreReqCategory"/>
		</before>
		<after>
			<amOnPage url="admin/admin/auth/logout/" stepKey="amOnLogoutPage"/>
			<deleteData createDataKey="createPreReqCategory" stepKey="deletePreReqCategory"/>
		</after>

		<actionGroup ref="LoginAsAdmin" stepKey="loginAsAdmin1"/>
		<actionGroup ref="FillAdminSimpleProductForm" stepKey="fillProductFieldsInAdmin">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="simpleProduct" value="_defaultProduct"/>
		</actionGroup>

		<actionGroup ref="AddMyExtensionData" stepKey="extensionField">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>

		<actionGroup ref="AssertProductInStorefrontCategoryPage" stepKey="assertProductInStorefront1">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontProductPage" stepKey="assertProductInStorefront2">
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>

		<actionGroup ref="AssertMyExtensionDataExists" stepKey="assertExtensionInformation">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>

	</test>


## Action Groups
Base Action Group

	<actionGroup name="FillAdminSimpleProductForm">
		<arguments>
			<argument name="category"/>
			<argument name="simpleProduct"/>
		</arguments>
		<amOnPage url="{{AdminProductIndexPage.url}}" stepKey="navigateToProductIndex"/>
		<click selector="{{AdminProductGridActionSection.addProductToggle}}" stepKey="clickAddProductDropdown"/>
		<click selector="{{AdminProductGridActionSection.addSimpleProduct}}" stepKey="clickAddSimpleProduct"/>
		<fillField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="fillName"/>
		<fillField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="fillSKU"/>
		<fillField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="fillPrice"/>
		<fillField userInput="{{simpleProduct.quantity}}" selector="{{AdminProductFormSection.productQuantity}}" stepKey="fillQuantity"/>
		<searchAndMultiSelectOption selector="{{AdminProductFormSection.categoriesDropdown}}" parameterArray="[{{category.name}}]" stepKey="searchAndSelectCategory"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSection"/>
		<fillField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="fillUrlKey"/>
		<click selector="{{AdminProductFormActionSection.saveButton}}" stepKey="saveProduct"/>
		<seeElement selector="{{AdminProductMessagesSection.successMessage}}" stepKey="assertSaveMessageSuccess"/>
		<seeInField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="assertFieldName"/>
		<seeInField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="assertFieldSku"/>
		<seeInField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="assertFieldPrice"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSectionAssert"/>
		<seeInField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="assertFieldUrlKey"/>
	</actionGroup>

Extension Action Group Merge

	<actionGroup name="FillAdminSimpleProductForm">
		<!-- This will be added after the step "fillQuantity" on line 12 in the above test. -->
		<click selector="{{MyExtensionSection.myCheckbox}}" stepKey="clickMyCheckbox" after="fillQuantity"/>
	</actionGroup>

Resultant Action Group

	<actionGroup name="FillAdminSimpleProductForm">
		<arguments>
			<argument name="category"/>
			<argument name="simpleProduct"/>
		</arguments>
		<amOnPage url="{{AdminProductIndexPage.url}}" stepKey="navigateToProductIndex"/>
		<click selector="{{AdminProductGridActionSection.addProductToggle}}" stepKey="clickAddProductDropdown"/>
		<click selector="{{AdminProductGridActionSection.addSimpleProduct}}" stepKey="clickAddSimpleProduct"/>
		<fillField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="fillName"/>
		<fillField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="fillSKU"/>
		<fillField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="fillPrice"/>
		<fillField userInput="{{simpleProduct.quantity}}" selector="{{AdminProductFormSection.productQuantity}}" stepKey="fillQuantity"/>


		<click selector="{{MyExtensionSection.myCheckbox}}" stepKey="clickMyCheckbox"/>

		<searchAndMultiSelectOption selector="{{AdminProductFormSection.categoriesDropdown}}" parameterArray="[{{category.name}}]" stepKey="searchAndSelectCategory"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSection"/>
		<fillField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="fillUrlKey"/>
		<click selector="{{AdminProductFormActionSection.saveButton}}" stepKey="saveProduct"/>
		<seeElement selector="{{AdminProductMessagesSection.successMessage}}" stepKey="assertSaveMessageSuccess"/>
		<seeInField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="assertFieldName"/>
		<seeInField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="assertFieldSku"/>
		<seeInField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="assertFieldPrice"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSectionAssert"/>
		<seeInField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="assertFieldUrlKey"/>
	</actionGroup>
## Data
Base Data

	<entity name="SimpleProduct" type="product">
		<data key="sku" unique="suffix">SimpleProduct</data>
		<data key="type_id">simple</data>
		<data key="attribute_set_id">4</data>
		<data key="name" unique="suffix">SimpleProduct</data>
		<data key="price">123.00</data>
		<data key="visibility">4</data>
		<data key="status">1</data>
		<data key="quantity">1000</data>
		<data key="urlKey" unique="suffix">simpleproduct</data>
		<data key="weight">1</data>
		<requiredEntity type="product_extension_attribute">EavStockItem</requiredEntity>
		<requiredEntity type="custom_attribute_array">CustomAttributeCategoryIds</requiredEntity>
	</entity>

Extension Data Merge

	<entity name="SimpleProduct" type="product">
		<!-- myExtensionData will simply be added to the product and quantity will be changed to 1001. -->
		<data key="quantity">1001</data>
		<data key="myExtensionData">dataHere</data>
	</entity>

Resultant Data

	<entity name="SimpleProduct" type="product">
		<data key="sku" unique="suffix">SimpleProduct</data>
		<data key="type_id">simple</data>
		<data key="attribute_set_id">4</data>
		<data key="name" unique="suffix">SimpleProduct</data>
		<data key="price">123.00</data>
		<data key="visibility">4</data>
		<data key="status">1</data>
		<data key="quantity">1001</data>
		<data key="urlKey" unique="suffix">simpleproduct</data>
		<data key="weight">1</data>
		<requiredEntity type="product_extension_attribute">EavStockItem</requiredEntity>
		<requiredEntity type="custom_attribute_array">CustomAttributeCategoryIds</requiredEntity>
		<data key="myExtensionData">dataHere</data>
	</entity>
## Pages
Base Page

	<page name="AdminCategoryPage" url="catalog/category/" area="admin" module="Magento_Catalog">
		<section name="AdminCategorySidebarActionSection"/>
		<section name="AdminCategoryMainActionsSection"/>
		<section name="AdminCategorySidebarTreeSection"/>
		<section name="AdminCategoryBasicFieldSection"/>
		<section name="AdminCategorySEOSection"/>
		<section name="AdminCategoryProductsSection"/>
		<section name="AdminCategoryProductsGridSection"/>
		<section name="AdminCategoryModalSection"/>
		<section name="AdminCategoryMessagesSection"/>
		<section name="AdminCategoryContentSection"/>
	</page>

Extension Page Merge

	<page name="AdminCategoryPage" url="catalog/category/" area="admin" module="Magento_Catalog">
		<!-- myExtensionSection will simply be added to the page -->
		<section name="MyExtensionSection"/>
	</page>

Resultant Page

	<page name="AdminCategoryPage">
		<section name="AdminCategorySidebarActionSection"/>
		<section name="AdminCategoryMainActionsSection"/>
		<section name="AdminCategorySidebarTreeSection"/>
		<section name="AdminCategoryBasicFieldSection"/>
		<section name="AdminCategorySEOSection"/>
		<section name="AdminCategoryProductsSection"/>
		<section name="AdminCategoryProductsGridSection"/>
		<section name="AdminCategoryModalSection"/>
		<section name="AdminCategoryMessagesSection"/>
		<section name="AdminCategoryContentSection"/>
		<section name="MyExtensionSection"/>
	</page>
## Sections
Base Section

	<section name="ProductsPageSection">
		<element name="addProductButton" type="button" selector="//button[@id='add_new_product-button']"/>
		<element name="checkboxForProduct" type="button" selector="//*[contains(text(),'{{args}}')]/parent::td/preceding-sibling::td/label[@class='data-grid-checkbox-cell-inner']" parameterized="true"/>
		<element name="actions" type="button" selector="//div[@class='col-xs-2']/div[@class='action-select-wrap']/button[@class='action-select']"/>
		<element name="delete" type="button" selector="//*[contains(@class,'admin__data-grid-header-row row row-gutter')]//*[text()='Delete']"/>
		<element name="ok" type="button" selector="//button[@data-role='action']//span[text()='OK']"/>
		<element name="deletedSuccessMessage" type="button" selector="//*[@class='message message-success success']"/>
	</section>

Extension Section Merge

	<section name="ProductsPageSection">
		<!-- myExtensionElement will simply be added to the page -->
		<element name="myExtensionElement" type="button" selector="input.myExtension"/>
	</section>

Resultant Section

	<section name="ProductsPageSection">
		<element name="addProductButton" type="button" selector="//button[@id='add_new_product-button']"/>
		<element name="checkboxForProduct" type="button" selector="//*[contains(text(),'{{args}}')]/parent::td/preceding-sibling::td/label[@class='data-grid-checkbox-cell-inner']" parameterized="true"/>
		<element name="actions" type="button" selector="//div[@class='col-xs-2']/div[@class='action-select-wrap']/button[@class='action-select']"/>
		<element name="delete" type="button" selector="//*[contains(@class,'admin__data-grid-header-row row row-gutter')]//*[text()='Delete']"/>
		<element name="ok" type="button" selector="//button[@data-role='action']//span[text()='OK']"/>
		<element name="deletedSuccessMessage" type="button" selector="//*[@class='message message-success success']"/>
		<element name="myExtensionElement" type="button" selector="input.myExtension"/>
	</section>


# Extending
Only Test, Action Group, and Data objects in the MFTF Framework can be extended. Extending can be very useful for extension developers since it won't affect already existing tests.

Also remember, consult [when to use extends](https://devdocs.magento.com/mftf/2.3/best-practices.html#when-to-use-extends) when deciding whether to merge or extend.

## Tests
Base Test

	<test name="AdminCreateSimpleProductTest">
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/>
			<title value="Admin should be able to create a Simple Product"/>
			<description value="Admin should be able to create a Simple Product"/>
			<severity value="CRITICAL"/>
			<testCaseId value="MAGETWO-23414"/>
			<group value="product"/>
		</annotations>
		<before>
			<createData entity="_defaultCategory" stepKey="createPreReqCategory"/>
		</before>
		<after>
			<amOnPage url="admin/admin/auth/logout/" stepKey="amOnLogoutPage"/>
			<deleteData createDataKey="createPreReqCategory" stepKey="deletePreReqCategory"/>
		</after>

		<actionGroup ref="LoginAsAdmin" stepKey="loginAsAdmin1"/>
		<actionGroup ref="FillAdminSimpleProductForm" stepKey="fillProductFieldsInAdmin">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="simpleProduct" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontCategoryPage" stepKey="assertProductInStorefront1">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontProductPage" stepKey="assertProductInStorefront2">
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
	</test>

Extended Test

	<test name="AdminCreateSimpleProductExtensionTest" extends="AdminCreateSimpleProductTest">
		<!-- Since this is its own test you need the annotations block -->
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/> <!-- you should leave this the same since it is part of the same group -->
			<title value="Admin should be able to create a Simple Product with my extension"/>
			<description value="Admin should be able to create a Simple Product with my extension via the product grid"/>
			<severity value="CRITICAL"/>
			<testCaseId value="Extension/Github Issue Number"/>
			<group value="product"/>
		</annotations>
		<!-- This will be added after the step "fillProductFieldsInAdmin" on line 20 in the above test. -->
		<actionGroup ref="AddMyExtensionData" stepKey="extensionField" after="fillProductFieldsInAdmin">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>


		<!-- This will be added after the step "assertProductInStorefront2" on line 28 in the above test. -->
		<actionGroup ref="AssertMyExtensionDataExists" stepKey="assertExtensionInformation" after="assertProductInStorefront2">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>
	</test>


__Note: There are two tests below.__

Resultant Tests

	<test name="AdminCreateSimpleProductTest">
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/>
			<title value="Admin should be able to create a Simple Product"/>
			<description value="Admin should be able to create a Simple Product"/>
			<severity value="CRITICAL"/>
			<testCaseId value="MAGETWO-23414"/>
			<group value="product"/>
		</annotations>
		<before>
			<createData entity="_defaultCategory" stepKey="createPreReqCategory"/>
		</before>
		<after>
			<amOnPage url="admin/admin/auth/logout/" stepKey="amOnLogoutPage"/>
			<deleteData createDataKey="createPreReqCategory" stepKey="deletePreReqCategory"/>
		</after>

		<actionGroup ref="LoginAsAdmin" stepKey="loginAsAdmin1"/>
		<actionGroup ref="FillAdminSimpleProductForm" stepKey="fillProductFieldsInAdmin">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="simpleProduct" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontCategoryPage" stepKey="assertProductInStorefront1">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontProductPage" stepKey="assertProductInStorefront2">
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
	</test>
	<test name="AdminCreateSimpleProductExtensionTest">
		<annotations>
			<features value="Catalog"/>
			<stories value="Create a Simple Product via Admin"/>
			<title value="Admin should be able to create a Simple Product with my extension"/>
			<description value="Admin should be able to create a Simple Product with my extension via the product grid"/>
			<severity value="CRITICAL"/>
			<testCaseId value="Extension/Github Issue Number"/>
			<group value="product"/>
		</annotations>
		<before>
			<createData entity="_defaultCategory" stepKey="createPreReqCategory"/>
		</before>
		<after>
			<amOnPage url="admin/admin/auth/logout/" stepKey="amOnLogoutPage"/>
			<deleteData createDataKey="createPreReqCategory" stepKey="deletePreReqCategory"/>
		</after>

		<actionGroup ref="LoginAsAdmin" stepKey="loginAsAdmin1"/>
		<actionGroup ref="FillAdminSimpleProductForm" stepKey="fillProductFieldsInAdmin">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="simpleProduct" value="_defaultProduct"/>
		</actionGroup>

		<actionGroup ref="AddMyExtensionData" stepKey="extensionField">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>

		<actionGroup ref="AssertProductInStorefrontCategoryPage" stepKey="assertProductInStorefront1">
			<argument name="category" value="$$createPreReqCategory$$"/>
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>
		<actionGroup ref="AssertProductInStorefrontProductPage" stepKey="assertProductInStorefront2">
			<argument name="product" value="_defaultProduct"/>
		</actionGroup>

		<actionGroup ref="AssertMyExtensionDataExists" stepKey="assertExtensionInformation">
			<argument name="extensionData" value="_myData"/>
		</actionGroup>

	</test>
## Action Groups
Base Action Group

	<actionGroup name="FillAdminSimpleProductForm">
		<arguments>
			<argument name="category"/>
			<argument name="simpleProduct"/>
		</arguments>
		<amOnPage url="{{AdminProductIndexPage.url}}" stepKey="navigateToProductIndex"/>
		<click selector="{{AdminProductGridActionSection.addProductToggle}}" stepKey="clickAddProductDropdown"/>
		<click selector="{{AdminProductGridActionSection.addSimpleProduct}}" stepKey="clickAddSimpleProduct"/>
		<fillField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="fillName"/>
		<fillField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="fillSKU"/>
		<fillField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="fillPrice"/>
		<fillField userInput="{{simpleProduct.quantity}}" selector="{{AdminProductFormSection.productQuantity}}" stepKey="fillQuantity"/>
		<searchAndMultiSelectOption selector="{{AdminProductFormSection.categoriesDropdown}}" parameterArray="[{{category.name}}]" stepKey="searchAndSelectCategory"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSection"/>
		<fillField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="fillUrlKey"/>
		<click selector="{{AdminProductFormActionSection.saveButton}}" stepKey="saveProduct"/>
		<seeElement selector="{{AdminProductMessagesSection.successMessage}}" stepKey="assertSaveMessageSuccess"/>
		<seeInField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="assertFieldName"/>
		<seeInField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="assertFieldSku"/>
		<seeInField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="assertFieldPrice"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSectionAssert"/>
		<seeInField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="assertFieldUrlKey"/>
	</actionGroup>

Extended Action Group

	<actionGroup name="FillAdminSimpleProductFormWithMyExtension" extends="FillAdminSimpleProductForm">
		<!-- This will be added after the step "fillQuantity" on line 12 in the above test. -->
		<click selector="{{MyExtensionSection.myCheckbox}}" stepKey="clickMyCheckbox" after="fillQuantity"/>
	</actionGroup>


__Note: There are two action groups below.__

Resultant Action Groups

	<actionGroup name="FillAdminSimpleProductForm">
		<arguments>
			<argument name="category"/>
			<argument name="simpleProduct"/>
		</arguments>
		<amOnPage url="{{AdminProductIndexPage.url}}" stepKey="navigateToProductIndex"/>
		<click selector="{{AdminProductGridActionSection.addProductToggle}}" stepKey="clickAddProductDropdown"/>
		<click selector="{{AdminProductGridActionSection.addSimpleProduct}}" stepKey="clickAddSimpleProduct"/>
		<fillField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="fillName"/>
		<fillField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="fillSKU"/>
		<fillField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="fillPrice"/>
		<fillField userInput="{{simpleProduct.quantity}}" selector="{{AdminProductFormSection.productQuantity}}" stepKey="fillQuantity"/>
		<searchAndMultiSelectOption selector="{{AdminProductFormSection.categoriesDropdown}}" parameterArray="[{{category.name}}]" stepKey="searchAndSelectCategory"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSection"/>
		<fillField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="fillUrlKey"/>
		<click selector="{{AdminProductFormActionSection.saveButton}}" stepKey="saveProduct"/>
		<seeElement selector="{{AdminProductMessagesSection.successMessage}}" stepKey="assertSaveMessageSuccess"/>
		<seeInField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="assertFieldName"/>
		<seeInField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="assertFieldSku"/>
		<seeInField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="assertFieldPrice"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSectionAssert"/>
		<seeInField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="assertFieldUrlKey"/>
	</actionGroup>
	<actionGroup name="FillAdminSimpleProductFormWithMyExtension">
		<arguments>
			<argument name="category"/>
			<argument name="simpleProduct"/>
		</arguments>
		<amOnPage url="{{AdminProductIndexPage.url}}" stepKey="navigateToProductIndex"/>
		<click selector="{{AdminProductGridActionSection.addProductToggle}}" stepKey="clickAddProductDropdown"/>
		<click selector="{{AdminProductGridActionSection.addSimpleProduct}}" stepKey="clickAddSimpleProduct"/>
		<fillField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="fillName"/>
		<fillField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="fillSKU"/>
		<fillField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="fillPrice"/>
		<fillField userInput="{{simpleProduct.quantity}}" selector="{{AdminProductFormSection.productQuantity}}" stepKey="fillQuantity"/>


		<click selector="{{MyExtensionSection.myCheckbox}}" stepKey="clickMyCheckbox"/>

		<searchAndMultiSelectOption selector="{{AdminProductFormSection.categoriesDropdown}}" parameterArray="[{{category.name}}]" stepKey="searchAndSelectCategory"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSection"/>
		<fillField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="fillUrlKey"/>
		<click selector="{{AdminProductFormActionSection.saveButton}}" stepKey="saveProduct"/>
		<seeElement selector="{{AdminProductMessagesSection.successMessage}}" stepKey="assertSaveMessageSuccess"/>
		<seeInField userInput="{{simpleProduct.name}}" selector="{{AdminProductFormSection.productName}}" stepKey="assertFieldName"/>
		<seeInField userInput="{{simpleProduct.sku}}" selector="{{AdminProductFormSection.productSku}}" stepKey="assertFieldSku"/>
		<seeInField userInput="{{simpleProduct.price}}" selector="{{AdminProductFormSection.productPrice}}" stepKey="assertFieldPrice"/>
		<click selector="{{AdminProductSEOSection.sectionHeader}}" stepKey="openSeoSectionAssert"/>
		<seeInField userInput="{{simpleProduct.urlKey}}" selector="{{AdminProductSEOSection.urlKeyInput}}" stepKey="assertFieldUrlKey"/>
	</actionGroup>
## Data
Base Data

	<entity name="SimpleProduct" type="product">
		<data key="sku" unique="suffix">SimpleProduct</data>
		<data key="type_id">simple</data>
		<data key="attribute_set_id">4</data>
		<data key="name" unique="suffix">SimpleProduct</data>
		<data key="price">123.00</data>
		<data key="visibility">4</data>
		<data key="status">1</data>
		<data key="quantity">1000</data>
		<data key="urlKey" unique="suffix">simpleproduct</data>
		<data key="weight">1</data>
		<requiredEntity type="product_extension_attribute">EavStockItem</requiredEntity>
		<requiredEntity type="custom_attribute_array">CustomAttributeCategoryIds</requiredEntity>
	</entity>

Extended Data

	<entity name="ExtensionProduct" type="product" extends="SimpleProduct">
		<!-- myExtensionData will simply be added to the product and quantity will be changed to 1001. -->
		<data key="quantity">1001</data>
		<data key="myExtensionData">dataHere</data>
	</entity>


__Note: There are two data objects below.__

Resultant Data

	<entity name="SimpleProduct" type="product">
		<data key="sku" unique="suffix">SimpleProduct</data>
		<data key="type_id">simple</data>
		<data key="attribute_set_id">4</data>
		<data key="name" unique="suffix">SimpleProduct</data>
		<data key="price">123.00</data>
		<data key="visibility">4</data>
		<data key="status">1</data>
		<data key="quantity">1000</data>
		<data key="urlKey" unique="suffix">simpleproduct</data>
		<data key="weight">1</data>
		<requiredEntity type="product_extension_attribute">EavStockItem</requiredEntity>
		<requiredEntity type="custom_attribute_array">CustomAttributeCategoryIds</requiredEntity>
	</entity>
	<entity name="ExtensionProduct" type="product">
		<data key="sku" unique="suffix">SimpleProduct</data>
		<data key="type_id">simple</data>
		<data key="attribute_set_id">4</data>
		<data key="name" unique="suffix">SimpleProduct</data>
		<data key="price">123.00</data>
		<data key="visibility">4</data>
		<data key="status">1</data>
		<data key="quantity">1001</data>
		<data key="urlKey" unique="suffix">simpleproduct</data>
		<data key="weight">1</data>
		<requiredEntity type="product_extension_attribute">EavStockItem</requiredEntity>
		<requiredEntity type="custom_attribute_array">CustomAttributeCategoryIds</requiredEntity>
		<data key="myExtensionData">dataHere</data>
	</entity>

