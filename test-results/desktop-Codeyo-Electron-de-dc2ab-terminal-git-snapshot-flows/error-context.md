# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: desktop.spec.ts >> Codeyo Electron desktop smoke >> opens a trusted workspace, exercises editor/run/problems/terminal/git/snapshot flows
- Location: e2e/desktop.spec.ts:67:7

# Error details

```
Error: expect(locator).toHaveClass(expected) failed

Locator: getByTestId('console-tab-problems')
Expected pattern: /active/
Received string:  ""
Timeout: 20000ms

Call log:
  - Expect "toHaveClass" with timeout 20000ms
  - waiting for getByTestId('console-tab-problems')
    44 × locator resolved to <button type="button" data-testid="console-tab-problems"> Problems </button>
       - unexpected value ""

```

```yaml
- button "Problems"
```

# Test source

```ts
  44  | 
  45  |     app = await electron.launch({
  46  |       args: ['.'],
  47  |       cwd: repoRoot,
  48  |       env: {
  49  |         ...process.env,
  50  |         CODEYO_E2E: '1',
  51  |         CODEYO_E2E_TRUST: '1',
  52  |         CODEYO_E2E_WORKSPACE: workspaceRoot,
  53  |         CODEYO_USER_DATA_DIR: userDataRoot,
  54  |       },
  55  |     });
  56  |     page = await app.firstWindow();
  57  |     await page.waitForLoadState('domcontentloaded');
  58  |   });
  59  | 
  60  |   test.afterEach(async () => {
  61  |     await app?.close();
  62  |     if (tempRoot) {
  63  |       await fs.rm(tempRoot, { recursive: true, force: true });
  64  |     }
  65  |   });
  66  | 
  67  |   test('opens a trusted workspace, exercises editor/run/problems/terminal/git/snapshot flows', async () => {
  68  |     await expect(page.locator('.studio-shell')).toBeVisible();
  69  |     await page.getByTestId('app-open-folder').click();
  70  | 
  71  |     await expect(page.getByRole('button', { name: /main\.py/i }).first()).toBeVisible();
  72  |     await page.getByRole('button', { name: /main\.py/i }).first().click();
  73  |     await expect(page.locator('.editor-ruler')).toContainText('src/main.py');
  74  | 
  75  |     const editor = page.locator('.cm-content').first();
  76  |     await editor.click();
  77  |     await page.keyboard.press(process.platform === 'darwin' ? 'Meta+End' : 'Control+End');
  78  |     await page.keyboard.insertText('\nprint("saved from e2e")');
  79  |     await page.keyboard.press(process.platform === 'darwin' ? 'Meta+S' : 'Control+S');
  80  |     await expect.poll(async () => fs.readFile(path.join(workspaceRoot, 'src', 'main.py'), 'utf8'))
  81  |       .toContain('saved from e2e');
  82  |     await expect(page.locator('.editor-ruler')).toContainText(/saved/i);
  83  | 
  84  |     await page.getByRole('button', { name: /^Search$/i }).click();
  85  |     await expect(page.locator('.cm-search')).toBeVisible();
  86  |     await page.keyboard.press('Escape');
  87  | 
  88  |     await page.getByRole('button', { name: /Go Line/i }).click();
  89  |     await page.getByLabel(/Line number/i).fill('1');
  90  |     await page.getByRole('button', { name: /^Go$/i }).click();
  91  |     await expect(page.locator('.editor-ruler')).toContainText(/LN 1/i);
  92  | 
  93  |     await page.getByTestId('app-run-current').click();
  94  |     await expect(page.getByRole('button', { name: /Task · src\/main\.py EXIT 0/i }))
  95  |       .toBeVisible({ timeout: 20_000 });
  96  |     await page.getByTestId('terminal-task-tab').click();
  97  |     await expect.poll(async () => page.locator('.xterm-rows').last().textContent())
  98  |       .toContain('codeyo e2e python');
  99  |     await expect.poll(async () => page.locator('.xterm-rows').last().textContent())
  100 |       .toContain('saved from e2e');
  101 | 
  102 |     await page.getByRole('button', { name: /main\.cpp/i }).first().click();
  103 |     await expect(page.locator('.editor-ruler')).toContainText('src/main.cpp');
  104 |     await page.getByTestId('app-run-current').click();
  105 |     await expect(page.getByRole('button', { name: /Task · src\/main\.cpp EXIT 0/i }))
  106 |       .toBeVisible({ timeout: 20_000 });
  107 |     await page.getByRole('button', { name: /Task · src\/main\.cpp EXIT 0/i }).click();
  108 |     await expect.poll(async () => page.locator('.xterm-rows').last().textContent())
  109 |       .toContain('codeyo e2e cpp');
  110 | 
  111 |     await page.getByTestId('terminal-shell-tab').click();
  112 |     await page.getByTestId('terminal-host').click();
  113 |     await page.keyboard.type('echo CODEYO_TERMINAL_E2E');
  114 |     await page.keyboard.press('Enter');
  115 |     await expect.poll(async () => page.locator('.xterm-rows').last().textContent(), { timeout: 15_000 })
  116 |       .toContain('CODEYO_TERMINAL_E2E');
  117 | 
  118 |     await page.getByTestId('right-tab-git').click();
  119 |     await expect(page.getByTestId('git-panel')).toBeVisible();
  120 |     await expect(page.getByTestId('git-unstaged-file-src/main.py')).toBeVisible({ timeout: 15_000 });
  121 | 
  122 |     await page.getByTestId('git-unstaged-compare-src/main.py').click();
  123 |     await expect(page.getByTestId('git-compare-workbench')).toBeVisible();
  124 |     await expect(page.getByTestId('git-compare-summary')).toContainText(/\+1/);
  125 |     await expect(page.getByTestId('git-compare-workbench')).toContainText('saved from e2e');
  126 | 
  127 |     await page.locator('[data-testid^="git-history-row-"]').first().click();
  128 |     await expect(page.getByTestId('git-compare-workbench')).toContainText('Initial e2e baseline');
  129 |     await expect(page.getByTestId('git-save-review-snapshot-file')).toBeVisible();
  130 |     await page.getByTestId('git-save-review-snapshot-file').click();
  131 | 
  132 |     await expect(page.getByTestId('channel-snapshots')).toHaveClass(/active/);
  133 |     const openSnapshotButton = page.locator('[data-testid^="journal-open-snapshot-"]').first();
  134 |     await expect(openSnapshotButton).toBeVisible({ timeout: 15_000 });
  135 |     await openSnapshotButton.click();
  136 |     await expect(page.getByTestId('snapshot-preview')).toBeVisible();
  137 |     await expect(page.getByTestId('snapshot-preview')).toContainText('Initial e2e baseline');
  138 |     await expect(page.getByTestId('snapshot-active-path')).toContainText(/[A-Za-z0-9]/);
  139 | 
  140 |     await page.getByTestId('channel-ide').click();
  141 |     await page.getByRole('button', { name: /broken\.py/i }).first().click();
  142 |     await expect(page.locator('.editor-ruler')).toContainText('src/broken.py');
  143 |     await page.getByTestId('app-run-current').click();
> 144 |     await expect(page.getByTestId('console-tab-problems')).toHaveClass(/active/, { timeout: 20_000 });
      |                                                            ^ Error: expect(locator).toHaveClass(expected) failed
  145 |     const problemItem = page.locator('[data-testid^="problem-item-src/broken.py-"]').first();
  146 |     await expect(problemItem).toBeVisible();
  147 |     await expect(problemItem).toContainText('RuntimeError');
  148 |     await problemItem.click();
  149 |     await expect(page.locator('.editor-ruler')).toContainText('src/broken.py');
  150 |     await expect(page.locator('.editor-ruler')).toContainText(/LN (2|4)/i);
  151 |   });
  152 | 
  153 |   async function git(args: string[]): Promise<void> {
  154 |     await execFileAsync('git', args, { cwd: workspaceRoot });
  155 |   }
  156 | });
  157 | 
```