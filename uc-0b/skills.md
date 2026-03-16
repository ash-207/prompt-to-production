# skills.md — UC-0B Policy Summary Skills

skills:
  - name: retrieve_policy
    description: Loads a policy file (.txt) and structures the content into numbered sections and clauses.
    input: File path (string).
    output: A dictionary where keys are clause numbers and values are the text of the clause.
    error_handling: Returns FILE_NOT_FOUND or MALFORMED_STRUCTURE if the file is missing or lacks clear numbering.

  - name: summarize_policy
    description: Takes the structured policy sections and produces a summary that adheres to all RICE enforcement rules.
    input: A dictionary of numbered sections/clauses.
    output: A summary string where each line corresponds to a clause, including its reference number and ensuring no condition drops.
    error_handling: Flags clauses that cannot be summarized as [VERBATIM] and refuses processing if the source is determined to be INCOMPLETE_SOURCE.
