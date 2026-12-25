# ចាប់ផ្តើមជាមួយ PyMT4

> **ការដំឡើងរហ័ស និងទិដ្ឋភាពទូទៅ** — ចាប់ផ្តើមធ្វើឱ្យការជួញដូររបស់អ្នកដំណើរការដោយស្វ័យប្រវត្តិជាមួយ PyMT4 (Python សម្រាប់ MetaTrader 4) ក្នុងរយៈពេលប៉ុន្មាននាទី។

---

## 🎯 PyMT4 ជាអ្វី?

**PyMT4** គឺជាបណ្ណាល័យ client Python សម្រាប់ប្រើប្រាស់ពិត ដែលមានសុវត្ថិភាពប្រភេទ សម្រាប់ភ្ជាប់ជាមួយ terminal **MetaTrader 4** តាម **gRPC** ដែលមានប្រសិទ្ធភាពខ្ពស់។ វាមិនត្រូវការ wrapper C++ DLL ដ៏ស្មុគស្មាញទេ ហើយផ្តល់ការជួញដូរតាមកម្មវិធីដោយផ្ទាល់ និងអាចទុកចិត្តបាន។

### 🌟 គុណសម្បត្តិសំខាន់ៗ
- **លំហូរទិន្នន័យខ្ពស់**៖ gRPC streaming ដើម សម្រាប់ tick តម្លៃ និងការប្រតិបត្តិការជួញដូរក្រោមមួយមិល្លីវិនាទី។
- **ស្ថាបត្យកម្មបីស្រទាប់**៖ gRPC កម្រិតទាប (`MT4Account`) method wrapper ដែលមានប្រភេទ (`MT4Service`) និងភាពងាយស្រួលកម្រិតខ្ពស់ (`MT4Sugar`)។
- **ការភ្ជាប់ដែលធន់**៖ ភ្ជាប់ឡើងវិញដោយស្វ័យប្រវត្តិ ការពន្យារពេលតាមស្វ័យគុណ និងការស្តារឡើងវិញនូវ channel ដោយថ្លា។
- **រួចរាល់សម្រាប់ប្រើប្រាស់ពិត**៖ បានផ្ទៀងផ្ទាត់ពេញលេញលើគណនីស្ថាប័ន ប្រព័ន្ធ hedge fund និង bot លក់រាយដោយស្វ័យប្រវត្តិ។

---

## 📦 ការដំឡើង

ដំឡើង PyMT4 តាមកម្មវិធីគ្រប់គ្រងកញ្ចប់ Python ស្តង់ដាររបស់អ្នក៖

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key និងការផ្ទៀងផ្ទាត់អត្តសញ្ញាណ

ការភ្ជាប់ទៅ endpoint ផលិតកម្ម MetaRPC (`mt4.mrpc.pro:443`) ត្រូវការ API key៖

1. **ចុះឈ្មោះ**៖ បង្កើតគណនីដោយឥតគិតថ្លៃនៅ [https://mrpc.pro/signup](https://mrpc.pro/signup)។
2. **បង្កើត API Key**៖ ក្នុងផ្ទាំងគ្រប់គ្រង MetaRPC Portal នៅ [https://mrpc.pro/my](https://mrpc.pro/my) ចូលទៅ **API Keys** ដើម្បីបង្កើត និងចម្លង API token ផ្ទាល់ខ្លួនរបស់អ្នក។
3. **កំណត់ការភ្ជាប់**៖ បញ្ជូន API key / token របស់អ្នក រួមជាមួយអាសយដ្ឋានម៉ាស៊ីនមេ (`mt4.mrpc.pro:443`) ក្នុងការកំណត់ការភ្ជាប់។

---

## 🆔 Account ID និងការផ្ទៀងផ្ទាត់ដោយស្វ័យប្រវត្តិ

Endpoint MetaRPC ត្រូវការការផ្ទៀងផ្ទាត់អត្តសញ្ញាណ និងការគ្រប់គ្រង session៖
1. **`APIKey`**៖ token ផ្ទៀងផ្ទាត់ផ្ទាល់ខ្លួនពី [https://mrpc.pro/my](https://mrpc.pro/my) (ទទួលបានដោយចុះឈ្មោះនៅ [https://mrpc.pro/signup](https://mrpc.pro/signup))។ ផ្ញើក្នុង header `APIKey`។
2. **`id`**៖ GUID នៃ session terminal ដែល `Connect` / `ConnectEx` ត្រឡប់មក (`terminalInstanceGuid`)។

> 💡 **ស្វ័យប្រវត្តិកម្មរលូន**៖ អ្នកមិនចាំបាច់ហៅ `GetId` ឬផ្តល់ header `id` ពេលភ្ជាប់ទេ។ ម៉ាស៊ីនមេបង្កើត GUID នៃ session ដោយស្វ័យប្រវត្តិនៅពេលភ្ជាប់ ហើយបញ្ជូនត្រឡប់ទៅអ្នកហៅ។ SDK ចាប់យក session ID នេះដោយស្វ័យប្រវត្តិ ហើយភ្ជាប់វាជាមួយ `APIKey` របស់អ្នកទៅរាល់ request និង subscription streaming បន្ទាប់។

## 🔌 ឧទាហរណ៍ភ្ជាប់អប្បបរមា

នេះជារបៀបងាយស្រួលក្នុងការចាប់ផ្តើម `MT4Account` ភ្ជាប់ទៅ terminal MetaTrader របស់អ្នក និងទាញយកសមតុល្យគណនី៖

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"សមតុល្យ៖ {summary.account_balance}, មូលធនសុទ្ធ៖ {summary.account_equity}")
```

---

## 🗺️ ផែនទីអានឯកសារ

ដើម្បីទទួលបានអត្ថប្រយោជន៍ពេញលេញពី PyMT4 សូមអានតាមលំដាប់ដែលបានណែនាំនេះ៖

1. **[project ដំបូងរបស់អ្នក](Your_First_Project.md)** — បង្កើត និងដំណើរការ project ដែលដំណើរការបានក្នុង ១០ នាទី។
2. **[ផែនទី Project](PROJECT_MAP.md)** — យល់ពីស្រទាប់ស្ថាបត្យកម្មទាំង ៣ និងលំហូរអន្តរកម្ម។
3. **[សទ្ទានុក្រម](GLOSSARY.md)** — ពាក្យសំខាន់ៗនៃ MetaTrader 4 និងការជួញដូរតាមក្បួនដោះស្រាយ។
4. **[MT4 សម្រាប់អ្នកចាប់ផ្តើម](MT4_For_Beginners.md)** — មគ្គុទ្ទេសក៍ដំឡើង terminal និងគណនី demo មួយជំហានម្តង។
5. **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** — ជាវ tick ព្រឹត្តិការណ៍ជួញដូរ និងការធ្វើបច្ចុប្បន្នភាព ticket / ប្រាក់ចំណេញនៃ order។
6. **[លេខកូដត្រឡប់](RETURN_CODES_REFERENCE.md)** — ឯកសារយោងពេញលេញនៃលេខកូដត្រឡប់ពី broker និង gateway។
