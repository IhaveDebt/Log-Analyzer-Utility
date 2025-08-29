// log_analyzer.ts
import * as fs from "fs";
import * as readline from "readline";

class LogAnalyzer {
  private errorCount: number = 0;
  private warningCount: number = 0;
  private infoCount: number = 0;
  private messages: Record<string, number> = {};

  async analyze(filePath: string): Promise<void> {
    if (!fs.existsSync(filePath)) {
      console.log("❌ Log file not found.");
      return;
    }

    const rl = readline.createInterface({
      input: fs.createReadStream(filePath),
      crlfDelay: Infinity,
    });

    for await (const line of rl) {
      if (line.includes("ERROR")) this.errorCount++;
      if (line.includes("WARN")) this.warningCount++;
      if (line.includes("INFO")) this.infoCount++;

      this.messages[line] = (this.messages[line] || 0) + 1;
    }

    this.printReport();
  }

  private printReport(): void {
    console.log("\n📊 Log Analysis Report:");
    console.log(`Errors: ${this.errorCount}`);
    console.log(`Warnings: ${this.warningCount}`);
    console.log(`Info: ${this.infoCount}`);

    console.log("\n🔝 Most Frequent Messages:");
    Object.entries(this.messages)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 5)
      .forEach(([msg, count]) => {
        console.log(`(${count}) ${msg}`);
      });
  }
}

// Example usage
const analyzer = new LogAnalyzer();
analyzer.analyze("server.log"); // replace with your log file
