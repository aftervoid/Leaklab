# Daily synthetic dataset

**Date:** 2026-12-09  
**Seed:** 20261209  
**Profile records:** 10000 per format  
**Synthetic password samples:** 5000 per format  
**Chunk size:** 500 rows per file

> Large exports are split into numbered chunks so each file stays manageable in GitHub.
> All records and samples are synthetic; no real credentials or breach data are included.

## Preview: first 5 profile records

| Record ID | Username | Email | Source | Type |
|---|---|---|---|---|
| ll-00000001 | demo_user_00000001 | user00000001@example.invalid | demo-directory | account-metadata |
| ll-00000002 | demo_user_00000002 | user00000002@example.invalid | demo-directory | contact |
| ll-00000003 | demo_user_00000003 | user00000003@example.invalid | training-fixture | account-metadata |
| ll-00000004 | demo_user_00000004 | user00000004@example.invalid | demo-directory | account-metadata |
| ll-00000005 | demo_user_00000005 | user00000005@example.invalid | training-fixture | account-metadata |

## Password-sample aggregate

- Samples analyzed: **5000**
- Average length: **15.53** characters

| Pattern | Count |
|---|---:|
| lowercase_digits | 1667 |
| three_word_phrase | 1667 |
| mixed_random | 1666 |

## Profile records

**JSONL chunks**
- [records-0001.jsonl](records/records-0001.jsonl)
- [records-0002.jsonl](records/records-0002.jsonl)
- [records-0003.jsonl](records/records-0003.jsonl)
- [records-0004.jsonl](records/records-0004.jsonl)
- [records-0005.jsonl](records/records-0005.jsonl)
- [records-0006.jsonl](records/records-0006.jsonl)
- [records-0007.jsonl](records/records-0007.jsonl)
- [records-0008.jsonl](records/records-0008.jsonl)
- [records-0009.jsonl](records/records-0009.jsonl)
- [records-0010.jsonl](records/records-0010.jsonl)
- [records-0011.jsonl](records/records-0011.jsonl)
- [records-0012.jsonl](records/records-0012.jsonl)
- [records-0013.jsonl](records/records-0013.jsonl)
- [records-0014.jsonl](records/records-0014.jsonl)
- [records-0015.jsonl](records/records-0015.jsonl)
- [records-0016.jsonl](records/records-0016.jsonl)
- [records-0017.jsonl](records/records-0017.jsonl)
- [records-0018.jsonl](records/records-0018.jsonl)
- [records-0019.jsonl](records/records-0019.jsonl)
- [records-0020.jsonl](records/records-0020.jsonl)

**CSV chunks**
- [records-0001.csv](records/records-0001.csv)
- [records-0002.csv](records/records-0002.csv)
- [records-0003.csv](records/records-0003.csv)
- [records-0004.csv](records/records-0004.csv)
- [records-0005.csv](records/records-0005.csv)
- [records-0006.csv](records/records-0006.csv)
- [records-0007.csv](records/records-0007.csv)
- [records-0008.csv](records/records-0008.csv)
- [records-0009.csv](records/records-0009.csv)
- [records-0010.csv](records/records-0010.csv)
- [records-0011.csv](records/records-0011.csv)
- [records-0012.csv](records/records-0012.csv)
- [records-0013.csv](records/records-0013.csv)
- [records-0014.csv](records/records-0014.csv)
- [records-0015.csv](records/records-0015.csv)
- [records-0016.csv](records/records-0016.csv)
- [records-0017.csv](records/records-0017.csv)
- [records-0018.csv](records/records-0018.csv)
- [records-0019.csv](records/records-0019.csv)
- [records-0020.csv](records/records-0020.csv)

## Synthetic password samples

**JSONL chunks**
- [password-samples-0001.jsonl](passwords/password-samples-0001.jsonl)
- [password-samples-0002.jsonl](passwords/password-samples-0002.jsonl)
- [password-samples-0003.jsonl](passwords/password-samples-0003.jsonl)
- [password-samples-0004.jsonl](passwords/password-samples-0004.jsonl)
- [password-samples-0005.jsonl](passwords/password-samples-0005.jsonl)
- [password-samples-0006.jsonl](passwords/password-samples-0006.jsonl)
- [password-samples-0007.jsonl](passwords/password-samples-0007.jsonl)
- [password-samples-0008.jsonl](passwords/password-samples-0008.jsonl)
- [password-samples-0009.jsonl](passwords/password-samples-0009.jsonl)
- [password-samples-0010.jsonl](passwords/password-samples-0010.jsonl)

**CSV chunks**
- [password-samples-0001.csv](passwords/password-samples-0001.csv)
- [password-samples-0002.csv](passwords/password-samples-0002.csv)
- [password-samples-0003.csv](passwords/password-samples-0003.csv)
- [password-samples-0004.csv](passwords/password-samples-0004.csv)
- [password-samples-0005.csv](passwords/password-samples-0005.csv)
- [password-samples-0006.csv](passwords/password-samples-0006.csv)
- [password-samples-0007.csv](passwords/password-samples-0007.csv)
- [password-samples-0008.csv](passwords/password-samples-0008.csv)
- [password-samples-0009.csv](passwords/password-samples-0009.csv)
- [password-samples-0010.csv](passwords/password-samples-0010.csv)

- [Machine-readable manifest](manifest.json)
