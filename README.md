# WDL Syntax Highlighting for Notepad++

A lightweight syntax highlighter for the **Workflow Description Language (WDL)** in Notepad++, designed for writing and editing computational workflows, including bioinformatics pipelines.

This project uses Notepad++'s native User Defined Language (UDL) 2.1 format and requires no additional plugins.

It is built using ChatGPT 6.2

## Features

- Automatic recognition of `.wdl` files.
- Syntax highlighting for workflow and task definitions, control statements, and section keywords.
- Highlighting of WDL data types, standard library functions, runtime attributes, strings, numbers, and comments.
- Support for variable interpolation (`~{...}` and `${...}`).
- Highlighting of multiline command blocks (`<<< ... >>>`).
- Code folding using curly braces.
- Light color scheme inspired by Visual Studio Code.
- Keyword coverage for common WDL 1.0, 1.1, and 1.2 constructs.

## Installation

1. Download [`WDL_NotepadPlusPlus.xml`](./WDL_NotepadPlusPlus.xml) from this repository (open the file and select **Download raw file**, or save the raw XML).
2. Open Notepad++.
3. Navigate to **Language → User Defined Language → Define your language...**.
4. Click **Import...** and select the downloaded XML file.
5. Restart Notepad++.
6. Open a `.wdl` file. If the language is not selected automatically, choose **Language → WDL**.

## Example

```wdl
version 1.0

workflow HelloWorkflow {
    call HelloTask

    output {
        File result = HelloTask.result
    }
}

task HelloTask {
    input {
        String name = "WDL"
    }

    command <<<
        echo "Hello, ~{name}!" > hello.txt
    >>>

    output {
        File result = "hello.txt"
    }

    runtime {
        cpu: 1
        memory: "1 GB"
    }
}
```

## Limitations

This is a syntax highlighter, not a WDL language server or validator. Notepad++ UDL has limited support for context-sensitive syntax, nested interpolation, and embedded shell commands. Highlighting may differ from dedicated WDL extensions. The XML is intended for a light editor theme; dark themes may require color adjustments. Full behavior across Notepad++ versions has not been verified.

## Contributing

Bug reports, suggestions, and pull requests are welcome. When reporting highlighting issues, please include a minimal WDL example and your Notepad++ version.

## References and acknowledgments

Inspired by the Broad Institute's WDL editor highlighting projects:

- [WDL extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=broadinstitute.wdl)
- [Broad Institute WDL Sublime syntax highlighter](https://github.com/broadinstitute/wdl-sublime-syntax-highlighter)
- [OpenWDL](https://openwdl.org/)
- [Notepad++ User Defined Language documentation](https://npp-user-manual.org/docs/user-defined-language-system/)

This is an independent Notepad++ adaptation and is not an official Broad Institute or OpenWDL release.
