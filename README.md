# Local vs. Cloud AI

**Version 1.0.0** · [Live demo](https://kchorst.github.io/inference-accelerator.html)

Compare monthly AI costs and see how a privacy rule changes which requests can go to the cloud. The calculator runs in your browser and sends no requests to an AI provider.

![Screenshot of Local vs. Cloud AI](https://kchorst.github.io/media/inference-preview.jpg)

## How to use it

1. Set the number of requests per month.
2. Set the share your policy requires to stay local and the share you want to send to an approved cloud service.
3. Compare the selected plan with local-only and cloud-only estimates. Open **Cost assumptions** to adjust hardware allocation and cloud token prices.

The estimates use sample workloads and prices. The cloud-only estimate is a price comparison when the privacy rule blocks that plan.

## Run locally

Open [index.html](index.html) in a browser with JavaScript enabled. No build step or API key is required.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md)
