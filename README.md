# 01-Product-Inventory-Planning
**Section**: 01 — Product-Inventory-Planning <br/>
**Workflow step**: Step 3 of 3<br/>
**Current version**: v1.3<br/>
**Status:** ✅ OpenAI · GPT-5.1 Codex Max, OpenAI · GPT-4.1 Mini<br/>
**Last updated:** March 2025<br/>
# Prompt Text (v1.3 — current)<br/>
**Role:** You are the Merchandising Manager at a mid-sized Australian retail company.<br/>
**Action:** Analyse the provided monthly sales data, compare product performance and determine which products should be prioritised for the upcoming Black Friday campaign.<br/>
**Context:** The company operates physical stores and an online retail platform across Melbourne, Sydney and Brisbane. The merchandising team needs to maximise campaign sales while considering product demand and available inventory.<br/>
**Input Data:**
Product	Store A	Store B	Store C	Online	Current stock	Retail price
Wireless Headphones	120	90	70	180	300	$50
Smart Watch	80	65	55	140	250	$40
Bluetooth Speaker	100	75	60	110	150	$30<br/>
**Analysis Requirements:**
1. Calculate and compare the total monthly sales of each product.
2. Identify the highest and lowest performing sales channels and regions for each product.
3. Compare current stock levels with monthly sales to assess inventory availability.
4. Rank products into High, Medium or Low campaign priority based on sales performance and stock availability.
5. Provide specific campaign strategies for each product, supported by actual sales figures.<br/>
**Expected Output:**
Present a table including:
- Product name
- Total monthly sales
- Regional sales breakdown
- Sales performance analysis
- Current stock level
- Campaign priority
- Recommended campaign strategy<br/>
Conclude with a short summary identifying the top products for Black Friday and explaining why they should be prioritised.
**Instructions:**
- Use accurate calculations and compare all products before ranking them.
- Support recommendations with specific figures from the provided data.
- Do not make unsupported assumptions about future demand or stock sufficiency.
- Do not confuse the ranking of products by sales volume.
- Use clear, concise and professional language.<br/>
# Intended Workflow
This prompt is **Step** 1 of the Black Friday campaign planning process.
- Trigger: Monthly sales and inventory data become available.
- Actor: Merchandising Manager (reviews and validates the AI-generated product prioritisation).
- Timing: Before conducting sales demand analysis for the Black Friday campaign.
- Next step: P02 (Sales Demand Analysis Assistant) uses the prioritised product list and historical sales data to analyse expected customer demand and support inventory planning<br/>
```python
    ("Monthly sales & inventory data available
                  ↓
             [P01 runs]
                  ↓
      Product prioritisation
                  ↓
     Merchandising Manager reviews
                  ↓
             [P02 runs]
                  ↓
       Sales Demand Analysis
                  ↓
    Demand forecasting & inventory planning")
```
# Problem Being Solved <br/>
In retail companies, Merchandising Managers spend time analyzing sales and inventory data to decide which products to prioritise for promotional campaigns.
When done manually, comparing sales performance across products, stores, and online channels can be time-consuming and lead to inconsistent decisions.
## Pain points addressed:
- Time-consuming analysis: The process of aggregating and comparing sales data across multiple stores and online channels is time-intensive.
- Difficulty in product prioritisation: It is challenging to determine which products to prioritise based on sales performance and inventory levels.
- Inventory management risks: There is a risk of prioritising high-demand products that have limited stock, potentially leading to stockouts.
- Inconsistent decision-making: Product selection may rely too heavily on subjective personal judgment rather than clear, data-driven criteria.
# Automation Potential <br/>
## Level: High <br/>
|Dimension|Assessment \|<br/>
| :--- | :--- |
|Repetitiveness \.        | High – Monthly sales analysis and product prioritisation follow a similar process each time \|<br/>
|Data availability \.     | Moderate – Merchandising Manager reviews AI recommendations and makes final campaign decisions\|<br/>
|Integration possibility \.| High – Could be integrated into the monthly reporting or Black Friday campaign planning workflow|<br/>
|Estimated time saving \. | To be measured – AI can reduce manual data comparison and report preparation time|<br/>

**Human-in-the-loop role:** The Merchandising Manager verifies data accuracy and evaluates AI-generated recommendations before determining product priorities, ensuring that final decisions remain grounded in human judgment|<br/>
**Scaling note:** The prompt can be applied across various stores, product groups, and campaigns, helping to standardize the analysis process, reduce manual work, and ensure consistency in business decision-making|<br/>
# ⚠️ Risks and Limitations
|Risk|	Level| Mitigation \|<br/>
| :--- |:---:|:--- |
Inaccurate data: Missing or outdated sales or inventory data can lead to incorrect product rankings and stock shortages | High \.|Check the completeness and accuracy of the data before running the prompt\.|
AI hallucination: AI may make unsupported assumptions, such as claiming stock is sufficient for Black Friday without demand forecasts\.| High \.|Require AI to use only provided data and flag missing information\.|
Misleading prioritisation: High sales volume does not necessarily mean a product has sufficient stock for promotions\.| Medium \.|Require AI to evaluate both sales performance and stock availability before ranking products\.|
Over-reliance on AI: Managers may follow AI recommendations without considering profit margins or business objectives\.| Medium \.|Require manager review and approval before final campaign decisions\.|<br/>

**Overall Risk Rating: MEDIUM** – Although AI can improve analysis efficiency, inaccurate data and unsupported recommendations may lead to poor merchandising decisions. Data validation and human oversight are essential to minimise these risks. <br/>
# 🔄 Version History
**Prompt Development & Iteration – P01**<br/>
*v1.0 — Initial Draft*
**Prompt:** Instruct the AI ​​to act as a Merchandising Manager, analyze monthly sales data, and identify products to prioritize for a Black Friday campaign. <br/>
**Output:** The AI ​​generated a sales summary table and product recommendations. However, the output focused primarily on sales performance, lacking a breakdown by sales channel, specific ranking criteria, or an assessment of inventory levels.<br/>
**Observed effect:** While the AI ​​correctly identified top-selling products, it made some unsubstantiated claims for instance, asserting that current inventory would be sufficient to meet Black Friday demand, despite the absence of any forecasting data. <br/>
**Lesson learned:** It is necessary to guide the AI ​​toward a more systematic analysis, incorporating specific criteria for comparing sales, inventory levels, and establishing priority rankings.<br/>
# 📊 A/B Test Results<br/>
|Criteria|	V1.1| V1.2 \| V1.3\| <br/>
| :--- |:---|:--- |
| Sales Analysis Accuracy\. |:3/5	\.|:4/5\.|:5/5\.|
| Inventory Assessment\. |:2/5	\.|:4/5\.|:.4.8/5\.|
| Product Prioritisation\. |:3/5	\.|:3.6/5\.|:4.5/5\.|
| Overall\. |:3/5	\.|:4/5\.|:5/5\.|<br/>
#  Related Prompts <br/>
Next in chain: [P02](https://github.com/nhatnam550102-code/P02-Sales-Demand-Analysis-Assistant.git) <br/>
