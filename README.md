# Read and Extract Text from PDF

### Name: Pranavesh Saikumar
### Regno: 212223040149
### Date: 4-10-2025

## Aim:
To create a UiPath workflow that reads and extracts text from a PDF file and saves the extracted content into a plain text file.

## Procedure:
Step 1: Create a New Process Open UiPath Studio and create a new process named PDFTextExtractor.

Step 2: Install PDF Activities (If Needed) Go to Manage Packages → Official → Search for UiPath.PDF.Activities.

Install and save.

Step 3: Add Variables Create the following variables:

Name Type Default Value (if any) pdfPath String "C:\Users\YourName\Documents\Sample.pdf" textData String (leave blank) textPath String "C:\Users\YourName\Documents\Output.txt"

Step 4: Add Read PDF Text Activity Drag and drop the Read PDF Text activity from PDF Activities.

Set the properties:

FileName: pdfPath

Output: textData

Enable Preserve Formatting (optional)

Step 5: Write Text to File Drag and drop Write Text File activity.

Set the properties:

FileName: textPath

Text: textData
## Workflow:

<img width="495" height="302" alt="image" src="https://github.com/user-attachments/assets/21759505-f07e-4275-9a0d-677274a84729" />

## Output:

<img width="1287" height="437" alt="image" src="https://github.com/user-attachments/assets/2201a216-57db-42a8-b6d5-2e2ff0ecd145" />

<img width="1006" height="627" alt="image" src="https://github.com/user-attachments/assets/f358429e-07f9-4797-803a-efb24bf72991" />

## Result:
The UiPath workflow successfully reads the content from a PDF file and writes it into a .txt file using built-in PDF and File activities.
