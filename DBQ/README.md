---
annotations_creators:
- other
language_creators:
- other
language:
- en
license:
- unknown
multilinguality:
- monolingual
source_datasets:
- original
task_categories:
- text-classification
- image-classification
- feature-extraction
- image-segmentation
- image-to-image
- image-to-text
- object-detection
- summarization
- zero-shot-image-classification
pretty_name: Germany - Chanel - Product-level price list
tags:
- webscraping
- ecommerce
- Chanel
- fashion
- fashion product
- image
- fashion image
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
dataset_info:
  features:
  - name: website_name
    dtype: string
  - name: competence_date
    dtype: string
  - name: country_code
    dtype: string
  - name: currency_code
    dtype: string
  - name: brand
    dtype: string
  - name: category1_code
    dtype: string
  - name: category2_code
    dtype: string
  - name: category3_code
    dtype: string
  - name: product_code
    dtype: string
  - name: title
    dtype: string
  - name: itemurl
    dtype: string
  - name: imageurl
    dtype: string
  - name: full_price
    dtype: float64
  - name: price
    dtype: float64
  - name: full_price_eur
    dtype: float64
  - name: price_eur
    dtype: float64
  - name: flg_discount
    dtype: int64
  splits:
  - name: train
    num_bytes: 777798
    num_examples: 1428
  download_size: 199720
  dataset_size: 777798
---
# Chanel web scraped data 

## About the website

In the EMEA region, particularly in **Germany**, the luxury fashion industry greatly evolved over the years. The **luxury fashion industry** features renowned brands such as **Chanel**, among others. Consumers in Germany exhibit a strong appetite for high-end fashion, thereby intensifying the competition in this sector. With the advent of digitization, many of these high-end brands have shifted to online platforms. Especially during the COVID-19 pandemic, **Ecommerce** has become pivotal in this industry. The dataset observed comprises the **Ecommerce product-list page (PLP) data** on Chanels product availability, prices, and sales in Germany, providing a detailed perspective of the brands digital market status.


## Link to **dataset**

[Germany - Chanel - Product-level price list dataset](https://www.databoutique.com/buy-data-page/Chanel%20Product-prices%20Germany/r/recTZkFTUHIvrjoB3)
