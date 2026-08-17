# # massgrave.dev - সম্পূর্ণ তথ্য ও গাইড

[MAS](https://massgrave.dev/) একটি ওপেন-সোর্স টুল যা Windows ও Office অ্যাক্টিভেশনের জন্য HWID, Ohook, TSforge ও KMS পদ্ধতি ব্যবহার করে।

## 📑 সূচিপত্র
- [MAS কি এবং কেন ব্যবহার করবেন?](#mas-কি-এবং-কেন-ব্যবহার-করবেন)
- [অ্যাক্টিভেশন পদ্ধতির তুলনা](#অ্যাক্টিভেশন-পদ্ধতির-তুলনা)
- [কীভাবে ব্যবহার করবেন (ব্যবহারকারীর গাইড)](#কীভাবে-ব্যবহার-করবেন-ব্যবহারকারীর-গাইড)
- [সতর্কতা ও নিরাপত্তা টিপস](#সতর্কতা-ও-নিরাপত্তা-টিপস)
- [সোর্স কোড ও লাইসেন্স](#সোর্স-কোড-ও-লাইসেন্স)

## MAS কী এবং কেন ব্যবহার করবেন?
MAS-এর পূর্ণাঙ্গ ডকুমেন্টেশন দেখুন [massgrave.dev]-এ (https://massgrave.dev/)। এটি ওপেন-সোর্স হওয়ায় এর কোড যেকোনো সময় ভেরিফাই করা সম্ভব।[reference:8]

## অ্যাক্টিভেশন পদ্ধতির তুলনা
| পদ্ধতি | সমর্থিত পণ্য | অ্যাক্টিভেশন মেয়াদ | ইন্টারনেট প্রয়োজন? |
| :--- | :--- | :--- | :--- |
| **HWID** | Windows 10, 11 | স্থায়ী | হ্যাঁ |
| **Ohook** | Office | স্থায়ী | না |
| **TSforge** | Windows, ESU, Office | স্থায়ী | হ্যাঁ |
| **Online KMS** | Windows, Office | ১৮০ দিন (রিনিউ টাস্ক দিয়ে আপডেট) | হ্যাঁ |

উল্লেখ্য: **KMS38** পদ্ধতিটি MAS v3.8 সংস্করণ থেকে বাদ দেওয়া হয়েছে।[reference:9]

## কীভাবে ব্যবহার করবেন (ব্যবহারকারীর গাইড)
1.  **পাওয়ারশেল পদ্ধতি:** Windows-এ পাওয়ারশেল খুলে নিচের কমান্ডটি দিন:
    ```powershell
    irm https://massgrave.dev/get | iex
    ```
2.  **ট্র্যাডিশনাল পদ্ধতি:** MAS স্ক্রিপ্টটি ডাউনলোড করে অ্যাডমিনিস্ট্রেটর হিসেবে রান করুন।[reference:10]

## সতর্কতা ও নিরাপত্তা টিপস
- **URL যাচাই করুন:** কমান্ডটি দেওয়ার আগে URL টি `massgrave.dev` কিনা নিশ্চিত হোন।[reference:11]
- **ISP ব্লক করলে:** কিছু ইন্টারনেট সার্ভিস প্রোভাইডার ওয়েবসাইট ব্লক করতে পারে। সেক্ষেত্রে ব্রাউজারে DNS-over-HTTPS (DoH) চালু করার পরামর্শ দেওয়া হয়।[reference:12]
- **ভুয়া স্ক্রিপ্ট থেকে সাবধান:** শুধুমাত্র অফিসিয়াল সোর্স (massgrave.dev ও massgravel-এর গিটহাব) থেকেই স্ক্রিপ্ট সংগ্রহ করুন।[reference:13]

## সোর্স কোড ও লাইসেন্স
এই প্রকল্পের মূল রিপোজিটরির লাইসেন্স GPL-3.0 এবং ডকুমেন্টেশনের লাইসেন্স CC-BY-4.0।

- **মূল রেপো:** [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts)
- **ডকুমেন্টেশন রেপো:** [massgravel/massgrave.dev](https://github.com/massgravel/massgrave.dev)-

---

## Installation

### Prerequisites
- [Git](https://git-scm.com/)
- The appropriate runtime/toolchain for this project

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/Microsoft-Activation-Scripts-MAS-.git
   cd Microsoft-Activation-Scripts-MAS-
   ```
2. Follow the project-specific setup (dependencies, environment variables, database, etc.).
3. Build and run the project using its standard commands.
