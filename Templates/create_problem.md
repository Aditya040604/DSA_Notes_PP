<%*
const allFolders = app.vault.getAllLoadedFiles().filter(f => f.children !== undefined);
const patternsFolder = allFolders.find(f => f.name.toLowerCase() === "patterns");
const problemsFolder = allFolders.find(f => f.name.toLowerCase() === "problems");

if (!patternsFolder || !problemsFolder) {
    new Notice("Could not find 'patterns' or 'problems' folder!");
    return;
}

const patternFiles = app.vault.getMarkdownFiles().filter(f => f.path.startsWith(patternsFolder.path + "/"));
if (patternFiles.length === 0) {
    new Notice(`No files found in ${patternsFolder.path}!`);
    return;
}

const selectedPattern = await tp.system.suggester(
    patternFiles.map(f => f.basename),
    patternFiles
);
if (!selectedPattern) return;

const problemName = await tp.system.prompt("New Problem Name (e.g., LeetCode 76 - Minimum Window Substring)");
if (!problemName) return;

const encPattern = encodeURIComponent(selectedPattern.basename);
const encProblem = encodeURIComponent(problemName);

// 1. Append the new problem link to the Pattern file
const newProblemLink = `- [${problemName}](../${encodeURIComponent(problemsFolder.name)}/${encProblem}.md)`;
await app.vault.process(selectedPattern, (content) => {
    return content.trimEnd() + `\n${newProblemLink}\n`;
});

// 2. Create the Problem file in problems/ and open it immediately (true = open)
const problemContent = `[← Go to Pattern](../${encodeURIComponent(patternsFolder.name)}/${encPattern}.md)\n\n`;
await tp.file.create_new(problemContent, problemName, true, problemsFolder);
-%>
