Here's a simple CWLTool that runs 'cat', i.e., it prints out the contents of a file to stdout.  The file is `hello-world.cwl`:
```
#!/usr/bin/env cwl-runner
#
#  This sample workflow simply echos its input
#
cwlVersion: v1.0
class: CommandLineTool
baseCommand: cat
inputs:
  infile:
    type: File
    inputBinding:
      position: 1
      
      
stdout: stdout.txt

outputs:
  - id: stdout
    type: File
    outputBinding:
      glob: stdout.txt
```
