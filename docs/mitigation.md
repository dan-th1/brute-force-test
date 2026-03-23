## 🔐 Scenario 1: FTP Protection

### What went wrong?

During the test, I was able to access FTP because:
- ❌ User and password were the same: `msfadmin:msfadmin` (default password)
- ❌ I could try thousands of passwords without being blocked
- ❌ FTP does not use encryption (password travels in plain text)

### How to protect?

#### 🔴 Essential

**1. Change default passwords**
```
✓ Never use passwords like: admin, password, 123456
✓ Use strong passwords: Mín@Senh4F0rt3!2024
✓ At least 12 characters mixing letters, numbers and symbols
```

**2. Limit login attempts**
```bash
# Install fail2ban (blocks after failed attempts)
sudo apt install fail2ban

# Configure: block after 3 wrong attempts
```
**What does this do?** After 3 password errors, the IP is blocked for 1 hour.

**3. Use SFTP instead of FTP**
```
FTP = Insecure (password visible on the network)
SFTP = Secure (everything encrypted)
```

#### 🟡 Important

**4. Restrict access by IP**
```bash
# Only allow access from known IPs
# Example: only my office can access
```

**5. Logs and alerts**
```bash
# Record who tried to access and when
# Receive email if there are many failed attempts
```

---
 
## 🌐 Cenário 2: Proteção do Formulário Web (DVWA)
 
### O que deu errado?
 
Consegui quebrar o login porque:
- ❌ Sem CAPTCHA (aquele "Não sou um robô")
- ❌ Senha muito fraca: `admin:password`
- ❌ Pude fazer centenas de tentativas automatizadas
 
### Como proteger?
 
#### 🔴 Essencial
 
**1. Adicionar CAPTCHA**
```html
<!-- Google reCAPTCHA - gratuito -->
Impede que robôs façam tentativas automáticas
```
**O que isso faz?** Força o atacante a provar que é humano antes de tentar login.
 
**2. Limitar tentativas por minuto**
```
Máximo: 5 tentativas a cada 60 segundos
Depois disso: aguardar 5 minutos para tentar novamente
```
 
**3. Senhas fortes obrigatórias**
```
Sistema deve exigir:
✓ Mínimo 8 caracteres
✓ Pelo menos 1 letra maiúscula
✓ Pelo menos 1 número
✓ Pelo menos 1 símbolo (@, #, $, etc)
```
 
#### 🟡 Importante
 
**4. Não revelar informações na mensagem de erro**
 
❌ **ERRADO:**
```
"Usuário 'admin' não encontrado"
"Senha incorreta para o usuário 'admin'"
```
 
✅ **CORRETO:**
```
"Usuário ou senha incorretos"
```
 
**Why?** If the system says "user not found", the attacker knows they need to try another user. If it says "incorrect password", they know the user exists!

**5. Two-Factor Authentication (2FA)**
```
1. Enter password
2. Enter code from phone (Google Authenticator)
```

---

## 🔒 Scenario 3: SMB Protection

### What went wrong?

The attack worked because:
- ❌ I was able to list all system users
- ❌ SMBv1 active (old and vulnerable version)
- ❌ Same weak password on multiple accounts

### How to protect?

#### 🔴 Essential

**1. Disable SMBv1**
```bash
# SMBv1 has serious security flaws
# Use SMBv2 or SMBv3

# Linux:
sudo nano /etc/samba/smb.conf
# Add:
min protocol = SMB2
```

**2. Block user enumeration**
```bash
# Prevent attackers from seeing user list
# /etc/samba/smb.conf
restrict anonymous = 2
```
**What does this do?** Attacker can no longer see who the system users are.

**3. Remove anonymous access**
```bash
# No one accesses without user and password
# No "guest" or "visitor"
```

#### 🟡 Important
 
**4. Block account after failed attempts**
```
After 3 wrong passwords → account blocked for 30 minutes
```

**5. Isolate SMB on the network**
```
SMB only accessible within the company
Blocked from the internet
```

---

## 🛡️ Golden Rules of Security

### 1. Strong Passwords - How to Create?

#### ❌ WEAK PASSWORDS (NEVER USE):
```
123456
password
admin
qwerty
nome123
datanascimento
```

#### ✅ STRONG PASSWORDS (EXAMPLES):
```
C@rr0V3rm3lh0!2024
M1nh@S3nh@F0rt3#99
P@ssW0rd_S3gur4!XyZ
```

#### 💡 Practical Tip:
```
Think of a phrase: "I live in Belo Horizonte since 2020"
Take the initials: EmBHd2020
Add symbols: Em@BH$d2020!
```

### 2. Principle of 3 Levels of Protection

```
🔴 Level 1: PREVENT
   └─ Strong passwords + CAPTCHA + Attempt limitation

🟡 Level 2: DETECT
   └─ Logs + Alerts + Monitoring

🟢 Level 3: RESPOND
   └─ Block IP + Investigate + Fix
```

### 3. Defense in Layers (Don't trust ONE thing only)

```
❌ WRONG: "I have a strong password, I'm protected"

✅ CORRECT:
   1. Strong password
   2. Attempt limitation
   3. CAPTCHA
   4. 2FA (two-factor authentication)
   5. Monitoring
```

**Why?** If one protection fails, the others still hold!

---

## 📋 Action List - Where to Start?

### Week 1: Basic
- [ ] Change ALL default passwords
- [ ] Create strong passwords (minimum 12 characters)
- [ ] Note passwords in a safe place (password manager)

### Week 2: Configurations
- [ ] Install fail2ban (blocks attempts)
- [ ] Add CAPTCHA to login forms
- [ ] Disable SMBv1

### Week 3: Monitoring
- [ ] Configure access logs
- [ ] Create alert for failed attempts
- [ ] Review logs weekly

### Month 1: Advanced
- [ ] Implement 2FA on important accounts
- [ ] Backup configurations
- [ ] Test if protections work

---

## 🎓 What I Learned from This Project

### Before the Challenge:
```
"Strong password is annoying to create"
"Who would want to invade my system?"
"A firewall already protects everything"
```

### After the Challenge:
```
✓ Weak passwords are broken in SECONDS
✓ Automated attacks test THOUSANDS of combinations
✓ A single protection is NOT enough
✓ Default configurations are easy targets
```

### Main Lessons:

**1. Attacks are easier than I thought**
   - With free tools (Medusa, Hydra)
   - In a few minutes
   - Without needing to be an "expert hacker"

**2. Defense in depth works**
   - Multiple layers of protection
   - If one fails, another holds

**3. Default configuration = DANGER**
   - Always change factory passwords
   - Disable unused services
   - Update systems regularly

---

## 🔍 How to Know if I'm Being Attacked?

### Warning Signs (Red Flags):

```
🚩 Many failed login attempts in the log
🚩 Attempts with non-existent users
🚩 Accesses at strange times (3am)
🚩 Logins from other countries
🚩 Robotic pattern (attempt every 2 seconds exactly)
```

### Where to Check:

```bash
# Linux - View last login attempts
sudo tail -f /var/log/auth.log

# View failed FTP attempts
sudo tail -f /var/log/vsftpd.log

# View failed SSH attempts
sudo grep "Failed password" /var/log/auth.log
```

---

## 📚 Next Steps to Continue Learning

### Free Courses:
- Cybrary - Introduction to Security
- TryHackMe - Practical Labs
- HackTheBox - Security Challenges

### Tools to Practice:
- DVWA - Vulnerable Web Application
- WebGoat - OWASP Training
- VulnHub - Vulnerable VMs to practice

### Books for Beginners:
- "Introduction to Computer Security" - Goodrich
- "Hacking: The Art of Exploitation" - Jon Erickson

---

## ✅ Basic Security Checklist

Use this list to check your systems:

### Authentication
- [ ] Strong passwords on ALL accounts
- [ ] No default passwords (admin, password, etc)
- [ ] Login attempt limitation
- [ ] CAPTCHA on important forms

### Network
- [ ] Active firewall
- [ ] Only necessary ports open
- [ ] SMBv1 disabled
- [ ] SFTP instead of FTP

### Monitoring
- [ ] Logs enabled
- [ ] Weekly log review
- [ ] Alerts configured

### Update
- [ ] Operating system updated
- [ ] Applications updated
- [ ] Security patches applied

---

## 💡 Final Tips

**1. Security is a process, not a product**
   - There is no "100% secure"
   - There's always room to improve
   - Review regularly

**2. Start simple**
   - Don't need to implement everything at once
   - Focus on essentials first
   - Add layers gradually

**3. Test your defenses**
   - Do periodic tests
   - Simulate attacks in controlled environment
   - Learn from each test

**4. Stay updated**
   - New vulnerabilities always emerge
   - Follow security news
   - Participate in communities

---

**Remember:** This document is based on the tests that I DID in a controlled environment. Each system is unique and may need specific measures!

---