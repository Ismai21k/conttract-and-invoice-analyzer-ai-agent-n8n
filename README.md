# Workflow: Contract & Invoice analyser

This document outlines the structure and flow of the "Contract & Invoice analyser" workflow.

## Nodes

The workflow consists of the following nodes:

### 1. When chat message received

*   **ID:** `58576878-69b1-42af-9987-6964b878fefc`
*   **Type:** `@n8n/n8n-nodes-langchain.chatTrigger`
*   **Description:** This node triggers the workflow when a new chat message is received. It is configured to allow file uploads.

### 2. Basic LLM Chain

*   **ID:** `13ab4d0d-86a5-421b-a8c4-4836b2b31747`
*   **Type:** `@n8n/n8n-nodes-langchain.chainLlm`
*   **Description:** This node processes the input from the chat message using a Large Language Model (LLM). It is configured to expect a structured output from the LLM.

### 3. Mistral Cloud Chat Model

*   **ID:** `f6051859-e8fa-4664-a09c-180d7d9becfc`
*   **Type:** `@n8n/n8n-nodes-langchain.lmChatMistralCloud`
*   **Description:** This node represents the Mistral Cloud Chat Model, which is the LLM used in this workflow.

### 4. Code

*   **ID:** `989d2647-b4ce-47f9-a275-ca74f5d3ca6b`
*   **Type:** `n8n-nodes-base.code`
*   **Description:** This node executes a JavaScript code snippet to parse the JSON output from the LLM.
*   **Code:**
    ```javascript
    // Get the raw JSON string from Mistral
    const raw = items[0].json.text;

    // Parse it into real JSON
    const parsed = JSON.parse(raw);

    return [
      {
        json: parsed
      }
    ];
    ```

### 5. If

*   **ID:** `1916f835-5d90-437e-a0b6-51918f316fd8`
*   **Type:** `n8n-nodes-base.if`
*   **Description:** This node checks if the `type` field in the JSON output from the previous node is equal to "contract".

### 6. Create file from text

*   **ID:** `98eed56c-6c54-4176-b2cb-306f3395eb79`
*   **Type:** `n8n-nodes-base.googleDrive`
*   **Description:** If the condition in the "If" node is true, this node creates a new file in Google Drive with a summary of the contract details.

### 7. Create spreadsheet

*   **ID:** `b67d1de9-f9c4-4b9c-8b54-5b9cef3d6772`
*   **Type:** `n8n-nodes-base.googleSheets`
*   **Description:** If the condition in the "If" node is false, this node creates a new spreadsheet in Google Sheets with the invoice details.

## Connections

The nodes are connected in the following order:

1.  `When chat message received` -> `Basic LLM Chain`
2.  `Mistral Cloud Chat Model` -> `Basic LLM Chain`
3.  `Basic LLM Chain` -> `Code`
4.  `Code` -> `If`
5.  `If` (true) -> `Create file from text`
6.  `If` (false) -> `Create spreadsheet`

## Images

### Contract Extractor
![Contract Extractor](contract%20extractor.png)

### Invoice Extractor
![Invoice Extractor](invoice%20extractor.png)

### Contract Text
![Contract Text](contract%20text.png)
