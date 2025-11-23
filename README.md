# dictionary-attack-simulation
A simple Python project that simulates a dictionary attack by matching MD5 password hashes with words from a dictionary file. Built for cybersecurity education.

## Performance & Complexity

### Time Complexity

The dictionary attack simulation has a linear time complexity of **O(n)**, where `n` is the number of words in the dictionary file.

**Breakdown:**
- **Dictionary reading**: O(n) - reads all words from the dictionary file
- **Hash computation**: O(1) per word - MD5 hashing is constant time
- **Hash comparison**: O(1) per word - string comparison is constant time
- **Overall**: O(n) - processes each word exactly once

### Performance Characteristics

**Small Wordlists (< 10,000 words)**
- **Execution Time**: < 1 second
- **Memory Usage**: Minimal (~1-5 MB)
- **Best For**: Testing, educational demonstrations

**Medium Wordlists (10,000 - 1,000,000 words)**
- **Execution Time**: 1-10 seconds
- **Memory Usage**: Moderate (~10-50 MB)
- **Best For**: Common password cracking, educational projects

**Large Wordlists (> 1,000,000 words)**
- **Execution Time**: 10+ seconds
- **Memory Usage**: Significant (50+ MB)
- **Best For**: Comprehensive password auditing

### Limitations

1. **Sequential Processing**: The current implementation processes words one at a time without parallelization
2. **Memory Constraints**: Loading very large dictionaries may consume significant RAM
3. **MD5 Limitations**: MD5 is cryptographically broken; modern systems use stronger hashing algorithms (SHA-256, bcrypt, scrypt)
4. **No Rainbow Tables**: This is a simple brute-force approach without optimization techniques like rainbow tables

### Scalability Considerations

- For wordlists exceeding 10 million entries, expect linear performance degradation
- Consider using memory-mapped files for extremely large dictionaries
- Multi-threading or multiprocessing can improve performance on multi-core systems
- Database-backed storage may be more efficient than in-memory processing for massive wordlists
