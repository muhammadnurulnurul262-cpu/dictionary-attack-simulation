# dictionary-attack-simulation
A simple Python project that simulates a dictionary attack by matching MD5 password hashes with words from a dictionary file. Built for cybersecurity education.



import hashlib

def hash_password(password):
    """Hash password menggunakan MD5 (untuk simulasi)."""
    return hashlib.md5(password.encode()).hexdigest()

def dictionary_attack(target_hash, dictionary_file):
    """Simulasi dictionary attack: coba cocokkan hash dengan kata dari file."""
    with open(dictionary_file, 'r') as file:
        for word in file:
            word = word.strip()  # Hapus whitespace
            if hash_password(word) == target_hash:
                return word  # Password ditemukan
    return None  # Tidak ditemukan

# Contoh penggunaan
if __name__ == "__main__":
    # Password target (simulasi: "password")
    target_password = "password"
    target_hash = hash_password(target_password)
    print(f"Hash target: {target_hash}")
    
    # Jalankan attack dengan dictionary.txt
    found = dictionary_attack(target_hash, "dictionary.txt")
    if found:
        print(f"Password ditemukan: {found}")
    else:
        print("Password tidak ditemukan dalam dictionary.")
