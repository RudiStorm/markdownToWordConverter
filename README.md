# Markdown to Word Generator (Custom Parser)

## Project Goal
The purpose of this project is to build a custom .NET Standard library that:

1. Parses Markdown files without using external Markdown libraries such as Markdig.  
2. Converts the parsed structure into a Word document (.docx) with proper styles applied.

The intent is to better understand how Markdown parsing works under the hood while creating a practical utility that can generate styled Word reports directly from Markdown.

---

## Version Plan

### Version 1: Markdown Parser
- Implement a basic parser for Markdown syntax:
  - Headings (#, ##, ###, etc.)
  - Paragraphs (split by double new lines)
  - Lists (- or * for bullets, 1. for numbered)
  - Code blocks (fenced with backticks or indentation)
- Represent parsed content as a collection of blocks, such as HeadingBlock, ParagraphBlock, ListBlock, and CodeBlock.
- Output will initially be text in the console showing how the parser interprets the input.

### Version 2: Word Document Generator
- Extend the project to generate a Word document from the parsed Markdown structure.
- Use either:
  - Open XML SDK for low-level control, or
  - DocX for a simpler API.
- Apply Word styles for each Markdown element:
  - Heading 1, Heading 2
  - Normal
  - ListParagraph
  - Code
- Save and open the resulting .docx file.

---

## Tech Stack
- .NET Standard Library
- System.IO for file reading
- Future Word output using either DocumentFormat.OpenXml or Xceed.Words.NET (DocX)

---

## Example Flow

Input (Markdown):
- Heading 1 → Report Title  
- Heading 2 → Overview  
- Paragraph → This is a test paragraph.  
- List → Item 1, Item 2  
- Code → Console.WriteLine("Hello World");  

Output (Word):
- Heading 1 → Report Title (Word style: Heading 1)  
- Heading 2 → Overview (Word style: Heading 2)  
- Paragraph → Normal style  
- List → Bullet points  
- Code → Monospaced font (Consolas)

---

## Future Ideas
- Support for bold, italic, and inline code
- Tables using the pipe (|) syntax
- Images with the Markdown image syntax
- Integration with Word templates (.dotx) for advanced styling

---

## Author Notes
This project is focused on learning first, productivity second.  
The main objectives are:
- Gaining a deeper understanding of Markdown parsing
- Designing a parser that produces an Abstract Syntax Tree (AST)
- Exploring how to generate Word documents programmatically
