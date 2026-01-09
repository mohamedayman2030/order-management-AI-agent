# Munder Difflin Multi-Agent Sales System

This project implements a sophisticated multi-agent system designed to automate the sales and inventory management workflow for the Munder Difflin Paper Company. Built using the `smolagents` framework, the system coordinates specialized AI agents to handle customer inquiries, verify stock, calculate dynamic pricing, and finalize orders.

## 🏗 System Architecture

The system utilizes an **Orchestration Model** where a central agent manages the workflow between specialized worker agents.



### Agent Roles & Responsibilities
* **Orchestrator Agent**: Acts as the central hub, parsing user requests and delegating tasks to specific worker agents in the correct sequence.
* **Inventory Agent**: Responsible for stock management, using the `inventory_check` tool to verify if requested quantities are available as of the transaction date.
* **Quoting Agent**: A financial specialist that calculates unit prices and applies tiered bulk discounts (10%, 30%, or 50%) via the `get_price` tool.
* **Ordering Agent**: Finalizes the sales process by recording transactions into the database using the `create_order` tool.

## 🛠 Tools and Helper Functions

The agents leverage a suite of Python tools that interface with a SQLite database (`munder_difflin.db`). All required core helper functions are integrated into the agent workflows:

| Agent | Tool / Responsibility | Helper Functions Integrated |
| :--- | :--- | :--- |
| **Inventory** | Stock Validation | `get_stock_level`, `get_all_inventory` |
| **Quoting** | Pricing & Logic | `get_supplier_delivery_date`, `search_quote_history` |
| **Ordering** | Transaction Management | `create_transaction` |
| **Orchestrator** | Reporting & Oversight | `generate_financial_report`, `get_cash_balance` |

## 🔄 Workflow Process
1.  **Request Parsing**: The Orchestrator extracts item names, quantities, and dates from natural language prompts.
2.  **Inventory Check**: The Inventory Agent confirms availability.
3.  **Pricing Calculation**: The Quoting Agent determines the final cost after applying bulk discounts based on quantity thresholds.
4.  **Order Finalization**: The Ordering Agent creates a "sales" record in the transaction ledger.
5.  **Financial Reporting**: The system generates updated cash balance and inventory valuation reports after each transaction.

## 🚀 Getting Started

### Prerequisites
* Python 3.10+
* OpenAI API Key (configured in `.env` as `UDACITY_OPENAI_API_KEY`).

### Installation & Execution
1.  **Install Dependencies**: `pip install pandas numpy smolagents sqlalchemy python-dotenv`.
2.  **Initialize Database**: The system automatically sets up the SQLite database and seeds it with initial inventory and transaction history upon execution.
3.  **Run Tests**: Execute `python project_starter.py` to process the sample quote requests and generate the `test_results.csv` report.