# Goal
1. Convert all existing [Magento Functional tests](https://github.com/magento/magento2/tree/2.3-develop/dev/tests/functional/tests/app/Magento) to MFTF
2. Deprecate https://github.com/magento/mtf

# Conversion requirements:
1. All new MFTF tests created based on outdated MTF test must contain this annotation: `<group value="mtf_migrated" />`
2. MTF test must be marked as migrated by adding `<data name="tag" xsi:type="string">mftf_migrated:yes</data>` to appropriate variation.

**Example:**

MTF Test Variation [CreateTaxRateEntityTest:CreateTaxRateEntityTestVariation1](https://github.com/magento/magento2/blob/2.3-develop/dev/tests/functional/tests/app/Magento/Tax/Test/TestCase/CreateTaxRateEntityTest.xml#L10)

converted to MFTF test [AdminCreateTaxRateAllPostCodesTest](https://github.com/magento/magento2/blob/2.3-develop/app/code/Magento/Tax/Test/Mftf/Test/AdminCreateTaxRateAllPostCodesTest.xml)

Required MFTF annotation: [AdminCreateTaxRateAllPostCodesTest#L19](https://github.com/magento/magento2/blob/2.3-develop/app/code/Magento/Tax/Test/Mftf/Test/AdminCreateTaxRateAllPostCodesTest.xml#L19)

Required MTF tag: [CreateTaxRateEntityTest:CreateTaxRateEntityTestVariation1#L11](https://github.com/magento/magento2/blob/2.3-develop/dev/tests/functional/tests/app/Magento/Tax/Test/TestCase/CreateTaxRateEntityTest.xml#L11)