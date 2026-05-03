# Plan: ICD-10 Vector Update Agent

## Context

The user manually runs a multi-step Python workflow to update medical code vector files whenever ICD-10 updates are released (annually on Oct 1, occasionally mid-year). The workflow involves:
- Diffing vector files to find new codes
- Calling an LLM per code to get medical synonyms
- Merging with guardrails to prevent term overlap between codes
- Building a C++ solution to validate the merged file
- Iterating when the build fails due to overlap errors

This is an excellent agent candidate because of the **build → error → fix → rebuild feedback loop** in steps 4–5, which requires autonomous decision-making and retry logic — exactly what agents excel at.

---

## Is This a Good Agent Use Case?

**Yes — strongly.** Three signals make this ideal:

1. **Iterative loop with a stopping condition** — build until success, fixing guardrails each iteration
2. **Tool use across heterogeneous systems** — file I/O, LLM calls, shell build commands
3. **Structured decision-making** — error parsing → guardrail updates → re-merge follows a clear logic the agent can own

---

## Recommended Architecture

### LLM
Use **OpenAI `gpt-4o`** (organisation subscription).  
- Best medical terminology accuracy among GPT models
- Natively understands ICD-10 clinical language
- Fast enough for batched synonym generation

### Agent Framework
Use the **OpenAI Python SDK with function calling** (tool use).  
The agent runs a `while not build_success` loop, calling tools at each step.

```bash
pip install openai python-dotenv
```

```python
# .env
OPENAI_API_KEY=sk-org-...
```

### Tools to Define

| Tool | Purpose |
|------|---------|
| `compare_vector_files(current_vec_path, updated_icd10_path)` | Diff files; return list of new/missing codes with descriptions |
| `generate_synonyms(code, description, system_prompt)` | Call gpt-4o; return synonym terms for one code |
| `merge_vectors(existing_vec_path, new_terms_dict, guardrails_path)` | Apply rules/standards; write merged output file |
| `build_cpp_solution(merged_vec_path)` | Shell: run MSBuild; return `(success: bool, err_file_path: str)` |
| `read_build_errors(err_file_path)` | Parse .err file; return overlapping code pairs |
| `update_guardrails(overlapping_pairs, guardrails_path)` | Add new pair guards to prevent future overlap |

### Agent Loop (pseudocode)
```
1. missing_codes = compare_vector_files(current, updated_icd10)
2. new_terms = {}
   for each code in missing_codes:
       new_terms[code] = generate_synonyms(code, description, system_prompt)
3. merged_path = merge_vectors(existing, new_terms, guardrails)
4. success, err_path = build_cpp_solution(merged_path)
5. while not success:
       overlaps = read_build_errors(err_path)
       update_guardrails(overlaps, guardrails)
       merged_path = merge_vectors(existing, new_terms, guardrails)  # re-merge
       success, err_path = build_cpp_solution(merged_path)
6. Return final merged_path as candidate for model training
```

### Core Agent Code Pattern (OpenAI function calling)
```python
from openai import OpenAI

client = OpenAI()

tools = [
    {"type": "function", "function": {"name": "compare_vector_files",  ...}},
    {"type": "function", "function": {"name": "generate_synonyms",     ...}},
    {"type": "function", "function": {"name": "merge_vectors",         ...}},
    {"type": "function", "function": {"name": "build_cpp_solution",    ...}},
    {"type": "function", "function": {"name": "read_build_errors",     ...}},
    {"type": "function", "function": {"name": "update_guardrails",     ...}},
]

messages = [{"role": "user", "content": "Process new ICD-10 codes..."}]

while True:
    response = client.chat.completions.create(
        model="gpt-4o",
        tools=tools,
        messages=messages
    )
    if response.choices[0].finish_reason == "stop":
        break  # Agent decided it's done
    
    tool_result = execute_tool(response)
    messages.append(tool_result)
```

---

## Files to Create

| File | Description |
|------|-------------|
| `agents/icd10_vector_agent.py` | Main agent loop with OpenAI function calling |
| `agents/tools/file_tools.py` | `compare_vector_files`, `merge_vectors`, `update_guardrails` |
| `agents/tools/llm_tools.py` | `generate_synonyms` (gpt-4o call with medical system prompt) |
| `agents/tools/build_tools.py` | `build_cpp_solution` (MSBuild subprocess), `read_build_errors` |
| `agents/config/system_prompt.txt` | Medical synonym generation system prompt |
| `agents/config/settings.json` | Model name, batch size, max_retries, paths config |

---

## Key Design Decisions

- **GPT-4o for synonyms**: Strong ICD-10/clinical knowledge; consistent structured output for term lists
- **System prompt reuse**: Pass the same medical system prompt on every `generate_synonyms` call — keep it in `system_prompt.txt` so it's easy to tune without touching code
- **Max iterations guard**: `max_retries=10` on the build loop — agent stops and reports unresolvable overlaps rather than looping forever
- **Batch processing**: Process codes in configurable batches (default 20) to respect org API rate limits
- **Structured output**: Use OpenAI's `response_format={"type": "json_object"}` in `generate_synonyms` for reliable term list parsing

---

## Confirmed Decisions

- **LLM**: OpenAI `gpt-4o` via org subscription
- **Starting fresh** — no existing Python script to migrate; build from scratch
- **Build system**: Visual Studio / MSBuild — `build_cpp_solution` invokes `msbuild YourSolution.sln`
- **Autonomy**: Fully autonomous — agent iterates build → error → fix loop without human input, up to `max_retries=10`

---

## Estimated API Cost (gpt-4o, ~1000 new codes/year)

| Stage | Tokens | Est. Cost |
|-------|--------|-----------|
| Synonym generation (×1000 codes) | ~2M in, ~1M out | ~$25 |
| Agent orchestration calls | ~500K tokens | ~$5 |
| **Total per update cycle** | | **~$30/year** |

---

## Verification Plan

1. Run with a known set of test new codes against a sample vector file
2. Verify generated synonyms are medically appropriate for 2–3 codes (e.g., J08.5)
3. Introduce a deliberate term overlap to confirm build-error → guardrail-update loop resolves it
4. Confirm the final merged file builds successfully via MSBuild
5. Compare agent output against a manually created vector entry to validate term quality
