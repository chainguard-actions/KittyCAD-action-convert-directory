<!-- markdownlint-disable -->

# Hardening Report: KittyCAD--action-convert-directory/v0.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **KittyCAD--action-convert-directory/v0.0.2** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite step references an action by mutable tag instead of a full 40-char commit SHA: `uses: KittyCAD/action-install-cli@v0.1.1`.

Locations:

- `action.yml:24`

### script-injection (severity: high)

Step 'convert files' breaks rule (a): GitHub expressions are placed straight into the run: script. Offending lines: `mkdir -p "${{ inputs.output-directory }}"`, `FILES_TO_CONVERT=$(find ${{ inputs.input-directory }} -type f ...)` (also unquoted), and `RESULT=$(kittycad file convert $FILE "${{ inputs.output-directory }}/${BASENAME%.*}.${{ inputs.conversion-type }}")`. Input values are substituted into the script text before bash runs it, so a crafted input can run any command. It also breaks rule (b): `for FILE in ${FILES_TO_CONVERT[@]}`, `basename $FILE` and `kittycad file convert $FILE` expand data from the input directory without quotes. Fix: move each input into env: (e.g. INPUT_DIR, OUTPUT_DIR, CONVERSION_TYPE) and double-quote every expansion.

Locations:

- `action.yml:28`
- `action.yml:29`
- `action.yml:33`
- `action.yml:35`
- `action.yml:36`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.output-directory }}" appears directly in run: block of step "convert files"; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.input-directory }}" appears directly in run: block of step "convert files"; move to env: map

Locations:

- `action.yml:29`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.output-directory }}" appears directly in run: block of step "convert files"; move to env: map

Locations:

- `action.yml:36`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.conversion-type }}" appears directly in run: block of step "convert files"; move to env: map

Locations:

- `action.yml:36`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 129a70e..e75cb04 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,6 @@ description: Convert all 3D files in a given directory to your desired output
 branding:
   icon: box
   color: gray-dark
-
 inputs:
   kittycad-token:
     required: true
@@ -17,26 +16,40 @@ inputs:
   conversion-type:
     required: true
     description: 'options are dae, fbx, fbxb, obj, step and stl'
-
 runs:
   using: 'composite'
   steps:
     - uses: KittyCAD/action-install-cli@v0.1.1
     - name: convert files
       id: convert-files
       run: |
-        mkdir -p "${{ inputs.output-directory }}"
-        FILES_TO_CONVERT=$(find ${{ inputs.input-directory }} -type f \( -name "*.dae" -o -name "*.fbx" -o -name "*.obj" -o -name "*.step" -o -name "*.stl" \))
-
-        echo "converting:\n$FILES_TO_CONVERT\n"
-
-        for FILE in ${FILES_TO_CONVERT[@]}
-        do
-            BASENAME=$(basename $FILE)
-            RESULT=$(kittycad file convert $FILE "${{ inputs.output-directory }}/${BASENAME%.*}.${{ inputs.conversion-type }}")
-            echo "$RESULT\n"
-        done
+        mkdir -p "$INPUT_OUTPUT_DIRECTORY"
+        while IFS= read -r -d '' FILE; do
+            BASENAME=$(basename "$FILE")
+            RESULT=$(kittycad file convert "$FILE" "$INPUT_OUTPUT_DIRECTORY/${BASENAME%.*}.$INPUT_CONVERSION_TYPE")
+            echo "$RESULT"
+        done < <(find "$INPUT_INPUT_DIRECTORY" -type f \( -name "*.dae" -o -name "*.fbx" -o -name "*.obj" -o -name "*.step" -o -name "*.stl" \) -print0)
         echo "Done converting files!"
       shell: bash
-      env: 
+      env:
         KITTYCAD_TOKEN: ${{ inputs.kittycad-token }}
+        INPUT_INPUT_DIRECTORY: ${{ inputs.input-directory }}
+        INPUT_OUTPUT_DIRECTORY: ${{ inputs.output-directory }}
+        INPUT_CONVERSION_TYPE: ${{ inputs.conversion-type }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

Pinned KittyCAD/action-install-cli to e26335459a56f191468e88c61d66f3f0b7d5dd79 (v0.1.1). Moved inputs.input-directory/output-directory/conversion-type into env vars; rewrote the conversion loop to use find -print0 with a null-delimited while-read loop and quoted every expansion, matching the previous harden's patch.

