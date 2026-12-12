<%*
const patternName = await tp.system.prompt("Pattern Name (e.g., Sliding Window)");
if (!patternName) return;

const problemName = await tp.system.prompt("Problem Name (e.g., LeetCode 3 - Longest Substring)");
if (!problemName) return;

const allFolders = app.vault.getAllLoadedFiles().filter(f => f.children !== undefined);
const patternsFolder = allFolders.find(f => f.name.toLowerCase() === "patterns");
const problemsFolder = allFolders.find(f => f.name.toLowerCase() === "problems");

if (!patternsFolder || !problemsFolder) {
    new Notice("Could not find 'patterns' or 'problems' folder!");
    return;
}

const encPattern = encodeURIComponent(patternName);
const encProblem = encodeURIComponent(problemName);

// 1. Create the Problem file in problems/
const problemContent =`[← Go to Pattern](../${encodeURIComponent(patternsFolder.name)}/${encPattern}.md)\n\n`;
await tp.file.create_new(problemContent, problemName, false, problemsFolder);

// 2. Create the Pattern file in patterns/ and open it immediately (true = open)
const patternContent =`\n\n\n\n## Problems\n- [${problemName}](../${encodeURIComponent(problemsFolder.name)}/${encProblem}.md)\n`;
await tp.file.create_new(patternContent, patternName, true, patternsFolder);
-%>
