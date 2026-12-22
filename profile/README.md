<h1 align="center">GroupDocs.Conversion</h1>

<h3 align="center">Powerful Document Conversion API for 170+ File Formats</h1>

<p align="center">
  <strong>GroupDocs.Conversion</strong> is an enterprise-grade document conversion API. Convert 170+ file formats (PDF, Word, Excel, PowerPoint, images, email, CAD, HTML, Visio, Project, and more) with high fidelity, flexible page selection, watermarking, caching, and security options for server-side and embedded workflows.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/conversion/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/conversion/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/conversion/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/conversion/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/conversion/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/conversion)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)



## Latest Conversion News & Updates
* **NEW:** Released [GroupDocs.Conversion.Mcp](https://www.nuget.org/packages/GroupDocs.Conversion.Mcp) — an MCP server that lets AI agents (Claude, Cursor, GitHub Copilot) convert documents **locally**; files never leave your machine. [Get started](https://products.groupdocs.com/conversion/mcp/).
* Released [GroupDocs.Conversion for Node.js via Java 26.12](https://www.npmjs.com/package/@groupdocs/groupdocs.conversion) on npm.
* Published [GroupDocs.Conversion 26.11](https://www.nuget.org/packages/GroupDocs.Conversion/) for .NET on NuGet.
* Added sample flows for **DOCX to PDF with watermarks** and **CAD to PDF** in .NET examples.
* New guides on page-range conversion, caching, and password-protected documents at [GroupDocs.Conversion Blog](https://blog.groupdocs.com/category/conversion/).

## Supported Platforms & Repository Groups

### .NET Document Conversion (C#, ASP.NET, WinForms)
High-performance APIs for converting Office, PDF, images, CAD, email, HTML, Visio, and Project documents on .NET Framework and .NET Core.
* **[GroupDocs.Conversion-for-.NET](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-.NET)**: Core API with advanced conversion options, caching, and watermarking.
* **[Live Demos](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-.NET/tree/master/Demos/LiveDemos)**: UI samples powering the hosted demo apps.

```csharp
// Quick .NET Conversion Example (DOCX -> PDF, select pages + watermark)
using (Converter converter = new Converter("sample.docx"))
{
    var options = new PdfConvertOptions
    {
        Pages = new List<int> { 1, 3 },
        Watermark = new WatermarkOptions("Confidential")
    };
    converter.Convert("converted.pdf", options);
}
```

### Java Document Conversion (Maven, Spring Boot)
Native Java library for high-fidelity conversions across Office, PDF, images, email, CAD, HTML, and more.
* **[GroupDocs.Conversion-for-Java](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Java)**: Full Java API with page-level control, watermarking, and caching hooks.

```java
// Quick Java Conversion Example (XLSX -> PDF, specific sheets)
try (Converter converter = new Converter("report.xlsx")) {
    PdfConvertOptions options = new PdfConvertOptions();
    options.setSheets(new int[] {1, 2});
    converter.convert("report.pdf", options);
}
```

### Node.js Document Conversion (Node.js via Java)
Cross-platform Node.js integration wrapping the Java engine for unified conversions in JavaScript apps.
* **[GroupDocs.Conversion-for-Node.js-via-Java](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Node.js-via-Java)**: Runnable Node.js samples for Office/PDF/image conversions.

```javascript
// Quick Node.js Conversion Example (PDF -> DOCX)
const groupdocs = require('@groupdocs/groupdocs.conversion');

async function run() {
  const converter = new groupdocs.Converter('contract.pdf');
  const options = new groupdocs.WordProcessingConvertOptions();
  await converter.convert('contract.docx', options);
}

run().catch(console.error);
```

### Python Document Conversion (Python via .NET)
Python scripts powered by the .NET engine for batch conversions and automation.
* **[GroupDocs.Conversion-for-Python-via-.NET](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Python-via-.NET)**: Python API for Office, PDF, image, email, and CAD conversion tasks.

```python
# Quick Python Conversion Example (PDF -> JPG, page range)
from groupdocs.conversion import Converter
from groupdocs.conversion.options.convert import ImageConvertOptions

with Converter("slides.pdf") as converter:
    options = ImageConvertOptions(format="jpg")
    options.pages = [1, 2, 3]
    converter.convert("slides-page-{0}.jpg", options)
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents convert documents through the GroupDocs engine — **locally over MCP**; no uploads, no cloud, works in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Conversion.Mcp](https://github.com/groupdocs-conversion/GroupDocs.Conversion.Mcp)**: The MCP server (MIT) — one-click IDE install buttons, Docker image, NuGet tool.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer — wizard, per-client registration (Claude Desktop, Claude Code, VS Code, VS 2022, Cursor, Windsurf, Cline, Codex), and post-install verification.
* **[GroupDocs.Conversion.Mcp.Tests](https://github.com/groupdocs-conversion/GroupDocs.Conversion.Mcp.Tests)**: Integration suite that verifies every published release on Linux/macOS/Windows.

```bash
# Install and run in one command (.NET 10), then just ask your agent:
dnx GroupDocs.Conversion.Mcp --yes
```

> "Convert every DOCX in my /reports folder to PDF."
> "Turn report.pdf into Markdown for my knowledge base."

🌐 [Product page](https://products.groupdocs.com/conversion/mcp/) · 📘 [MCP documentation](https://docs.groupdocs.com/conversion/mcp/) · 📦 [NuGet](https://www.nuget.org/packages/GroupDocs.Conversion.Mcp) · 🐳 [Docker](https://github.com/orgs/groupdocs-conversion/packages/container/package/conversion-net-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-conversion/groupdocs-conversion-mcp) · [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

### Business Use-Cases
* **PDF/Office to PDF/A for compliance:** Standardize outputs for archiving and e-discovery.
* **Bid & proposal packaging:** Merge sources to PDF, add watermarks, and lock outputs.
* **Engineering drawing exchange:** CAD to PDF with layer/layout selection.
* **Email records management:** MSG/EML to PDF with attachments preserved.
* **Web-ready renditions:** HTML, PNG/JPG previews for portals and review apps.

---

## ✅ API Key Features & Benefits
* **170+ formats**: DOCX, PDF, XLSX, PPTX, HTML, MSG/EML, CAD, Visio, Project, images.
* **High fidelity**: Preserve layout, fonts, images, vector graphics, and metadata.
* **Page control**: Convert specific pages, ranges, or N consecutive pages.
* **Watermark & protect**: Add text/image watermarks; handle password-protected files.
* **Performance & scale**: Caching hooks, streaming, and linearized PDF output.
* **Content cleanup**: Remove annotations/attachments; grayscale or optimize outputs.
* **Info retrieval**: Extract document info (page count, author, creation date, etc.).

## 🆘 Technical Support & Resources
* **Documentation:** Full guides and tutorials at [docs.groupdocs.com/conversion](https://docs.groupdocs.com/conversion/).
* **Support:** Expert help at the [GroupDocs Free Support Forum](https://forum.groupdocs.com/c/conversion).
* **Evaluation:** Get a [Temporary License](https://purchase.groupdocs.com/temporary-license) for full feature testing.
* **Live Demo:** Try conversions online at [GroupDocs.Conversion apps](https://products.groupdocs.app/conversion/family).

## 🏷️ Tags

`mcp` `mcp-server` `ai-agents` `document-conversion` `file-converter-api` `pdf-to-word` `word-to-pdf` `excel-to-pdf` `ppt-to-pdf` `pdf-to-jpg` `html-to-pdf` `email-to-pdf` `cad-to-pdf` `docx-to-pdf` `pdf-to-docx` `batch-document-conversion` `server-side-conversion` `document-automation` `high-fidelity-conversion` `page-range-conversion` `watermarking-during-conversion` `conversion-sdk`

