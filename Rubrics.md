## Rubrics

The initial model is the MYP assessment system.

Each strand can have multiple rubrics:
* A general rubric that comes from IB – in many cases the primary purpose of the general rubric is to provide some guidance for writing the local default rubric.
* A local global default rubric tailored for the subject area as it is taught and assessed at that school. Among other uses, this rubric will be guidance for writing the, course default rubric.
* A subject default rubric, this is a general description of how the objective is assessed in a particular subject. The "lowest" level of these three that is available is used as the default when creating a rubric for a specific task.

```
    parent:integer   # The object the rubric relates to, typically a subject, course, task, or assessment.
    band:text        # The performance band, either a number (1), a range (1..2), otherwise a label.
    criterion:text   # A description of the requirements for this level.
    autoscore:code   # An eval-able hunk of text that can returns true if this band appears to be met.
    
    belongs_to strand
```