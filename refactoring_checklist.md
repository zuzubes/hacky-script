## Refactoring Checklist
 
### Issues Found:
- [ ] Top-level notebook code (cell 0, lines 18-66, 124-238) is monolithic: it loads the dataset, reshapes records, saves images, writes JSON, configures the client, runs the batch job, and prints results all in one flow.
- [ ] Function `get_product_listing` (lines 143-160) does too much: it encodes the image, builds the prompt, calls the API, and extracts the response.
- [ ] Function `process_all_products` (lines 192-218) does too much: it loops, logs progress, calls the API, parses output, adds metadata, catches errors, and rate-limits in one place.
- [ ] Function `parse_listing_to_json` (lines 163-189) hides parse failures by silently returning empty strings or empty lists when regex matches fail.
- [ ] Validation and error handling are weak for required inputs like `OPENAI_API_KEY` and `product["image_path"]`; missing values fail later instead of being checked up front.
- [ ] Error handling in `process_all_products` is too generic: it catches every exception and converts it into a string, which makes debugging harder and can hide root causes.
- [ ] Prompt text in `create_prompt` (lines 94-117) is fully hardcoded; it should be moved to a reusable template or constant.
- [ ] Hardcoded values are scattered throughout the notebook: dataset name, sample size, image folder, JSON filenames, model name, token limit, batch size, and sleep interval.
- [ ] File I/O logic is repeated across the notebook: saving images, writing `products.json`, writing `generated_listings.json`, and reading the output back could be wrapped in helpers.
- [ ] Success and failure result shaping in `process_all_products` duplicates shared metadata fields (`product_id`, `image_path`) and could be centralized in one helper.
- [ ] There is no explicit message when image loading fails in `encode_image`; the file-open error is left to propagate into the batch catch-all.
- [ ] The output parsing contract is fragile: if the model changes format, the code produces partial JSON without surfacing a parsing error.

### Priority:
1. Fix `process_all_products` and `parse_listing_to_json` first, because they combine multiple responsibilities and currently hide failures.
2. Refactor `get_product_listing` and `create_prompt` next, so API configuration, prompt generation, and request execution are separated.
3. Extract notebook setup and file I/O into helpers, and replace hardcoded values with constants or parameters.