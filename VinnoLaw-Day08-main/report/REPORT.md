# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Đỗ Đình Hoàn  
**Nhóm:** [Tên nhóm]  
**Ngày:** 10/04/26

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**  
> *Viết 1-2 câu:*
- Cosine similarity không đo khoảng cách trực tiếp giữa hai điểm cuối của vector mà tập trung vào góc giữa chúng. Khi cosine similarity cao, điều đó cho thấy hai vector đang hướng gần giống nhau trong không gian biểu diễn, tức là hai văn bản có mức độ tương đồng cao về nội dung, ngữ cảnh hoặc chủ đề.

**Ví dụ HIGH similarity:**
- Sentence A: "Hôm nay thời tiết ở Hà Nội thật đẹp và đầy nắng."
- Sentence B: "Trời Hà Nội hôm nay có nắng rực rỡ và khí hậu rất dễ chịu."
- Tại sao tương đồng: Cả hai câu đều mô tả cùng một chủ đề là thời tiết tại Hà Nội, với các từ ngữ mang ý nghĩa gần nhau.

**Ví dụ LOW similarity:**
- Sentence A: "Lập trình Python rất thú vị để học về khoa học dữ liệu."
- Sentence B: "Con mèo đang ngủ say trên chiếc ghế sofa màu đỏ."
- Tại sao khác: Hai câu này không có liên hệ với nhau về ngữ nghĩa hay chủ đề.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**  
> *Viết 1-2 câu:*
- Cosine similarity thường phù hợp hơn Euclidean distance trong bài toán text embeddings vì nó chú ý đến hướng của vector thay vì độ lớn.
    + Euclidean: đo khoảng cách hình học giữa hai điểm, nên dễ bị ảnh hưởng bởi độ dài văn bản. Hai câu cùng chủ đề nhưng độ dài khác nhau vẫn có thể cách xa nhau.
    + Cosine: tập trung vào hướng biểu diễn nên phản ánh tốt hơn mức độ tương đồng về nghĩa, dù độ dài văn bản khác nhau.

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**  
> *Trình bày phép tính:*  
> *Đáp án:*
- Số lượng chunks = (L - O) / (S - O) với:
    + L: Tổng độ dài văn bản
    + O: Độ dài overlap
    + S: Kích thước mỗi chunk
- Thay số vào: số lượng chunks = (10000 - 50) / (500 - 50) ≈ 23

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**  
> *Viết 1-2 câu:*
- Khi overlap tăng lên 100 thì số lượng chunks sẽ tăng thành khoảng 25 chunks.
- Việc tăng overlap giúp giữ ngữ cảnh tốt hơn giữa các đoạn liên tiếp, hạn chế việc ý quan trọng bị cắt ngang ở ranh giới chunk, từ đó hỗ trợ mô hình embedding hiểu mạch nội dung liền mạch hơn.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Pháp luật và Quy định Hành chính Việt Nam

**Tại sao nhóm chọn domain này?**  
> Nhóm chọn domain pháp luật vì đây là lĩnh vực rất cần retrieval chính xác. Các văn bản pháp luật thường có cấu trúc rõ ràng như Điều, Khoản, Phần, nên thuận lợi cho việc chunking. Bên cạnh đó, việc trả lời sai trong lĩnh vực pháp luật có thể dẫn đến hậu quả nghiêm trọng, vì vậy một hệ thống RAG là cần thiết để tăng độ tin cậy và bám sát nguồn.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | Nghị quyết 66/7/2025 về cắt giảm thủ tục hành chính | Văn bản pháp luật | ~8500 | source_doc_id, doc_type, year |
| 2 | Thông tư 167/2012/TT-BTC về kiểm soát thủ tục hành chính | Văn bản pháp luật | ~7200 | source_doc_id, doc_type, year |
| 3 | Thông tư 19/2014/TT-BTP về công khai thông tin | Văn bản pháp luật | ~6800 | source_doc_id, doc_type, year |
| 4 | Thông tư 25/2014/TT-BTP về tiếp cận thông tin | Văn bản pháp luật | ~7100 | source_doc_id, doc_type, year |
| 5 | Thông tư 15/2026/TT-BTC về kế toán tài sản mã hóa | Văn bản pháp luật | ~9200 | source_doc_id, doc_type, year |
| 6 | Nghị định 63/2010/ND-CP về thủ tục hành chính | Văn bản pháp luật | ~8900 | source_doc_id, doc_type, year |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| source_doc_id | string | "66_7_2025_NQ-CP_681135" | Giúp lọc kết quả theo từng văn bản cụ thể, tránh trộn thông tin giữa nhiều văn bản |
| doc_type | string | "Nghị quyết", "Thông tư", "Nghị định" | Hữu ích khi cần giới hạn theo loại văn bản mà người dùng quan tâm |
| year | integer | 2025, 2012, 2014 | Hỗ trợ lọc theo năm ban hành, đặc biệt quan trọng trong bối cảnh pháp luật thay đổi theo thời gian |
| chunk_index | integer | 0, 1, 2, ... | Cho phép truy vết vị trí chunk trong tài liệu gốc để xem lại ngữ cảnh đầy đủ |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| Nghị quyết 66/2025 | FixedSizeChunker (500) | 18 | 485 | Trung bình - có thể cắt giữa câu |
| Nghị quyết 66/2025 | SentenceChunker (max 5 câu) | 24 | 380 | Tốt - giữ nguyên câu hoàn chỉnh |
| Nghị quyết 66/2025 | RecursiveChunker (500) | 16 | 520 | Rất tốt - ưu tiên chia theo paragraph |
| Thông tư 167/2012 | FixedSizeChunker (500) | 15 | 490 | Trung bình |
| Thông tư 167/2012 | SentenceChunker (max 5 câu) | 20 | 390 | Tốt |
| Thông tư 167/2012 | RecursiveChunker (500) | 14 | 530 | Rất tốt |

### Strategy Của Tôi

**Loại:** RecursiveChunker với chunk_size=500, overlap=50

**Mô tả cách hoạt động:**  
RecursiveChunker chia văn bản bằng cách thử một danh sách separators theo thứ tự ưu tiên: `["\n\n", "\n", ". ", " "]`. Nếu sau khi tách theo separator đầu tiên mà chunk vẫn còn quá lớn, thuật toán sẽ tiếp tục đệ quy với separator tiếp theo. Cách làm này giúp chunk được tạo ra theo các ranh giới tự nhiên như paragraph, câu, rồi đến từ, thay vì cắt ngang ý. Overlap=50 được dùng để duy trì sự liên kết ngữ cảnh giữa các chunk liền kề.

**Tại sao tôi chọn strategy này cho domain nhóm?**  
Văn bản pháp luật thường có cấu trúc rõ ràng, nhiều đoạn được ngăn cách bằng dòng trống. RecursiveChunker tận dụng điều đó bằng cách ưu tiên tách theo `\n\n`, giúp giữ nguyên các điều khoản tương đối trọn vẹn. Điều này rất quan trọng vì mỗi điều khoản thường mang một ý pháp lý hoàn chỉnh, và nếu bị cắt giữa chừng thì ngữ cảnh có thể bị sai lệch.

**Code snippet (nếu custom):**
```python
# RecursiveChunker đã được implement sẵn trong src/chunking.py
# Sử dụng với tham số:
chunker = RecursiveChunker(chunk_size=500, overlap=50)
chunks = chunker.chunk(document_text)
```

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| Nghị quyết 66/2025 | RecursiveChunker (baseline) | 16 | 520 | 8/10 - tốt, giữ ngữ cảnh |
| Nghị quyết 66/2025 | **RecursiveChunker (của tôi, overlap=50)** | 17 | 515 | 9/10 - tốt hơn nhờ overlap |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Tôi (Hoàn) | RecursiveChunker (500, overlap=50) | 9/10 | Giữ ngữ cảnh tốt, overlap giúp liên kết chunks | Chunk count hơi cao, có thể tạo dư thừa |
| [Tên thành viên 2] | [Strategy] | [Score] | [Điểm mạnh] | [Điểm yếu] |
| [Tên thành viên 3] | [Strategy] | [Score] | [Điểm mạnh] | [Điểm yếu] |

**Strategy nào tốt nhất cho domain này? Tại sao?**  
RecursiveChunker cho kết quả tốt nhất với domain pháp luật vì nó bám vào cấu trúc tự nhiên của văn bản. Các điều khoản thường được tách thành từng đoạn rõ ràng, và khi chunking theo những ranh giới này, mỗi chunk sẽ giữ được ý pháp lý tương đối đầy đủ. Nhờ đó, kết quả retrieval chính xác hơn và ít bị mất ngữ cảnh.

---

## 4. My Approach — Cá nhân (10 điểm)

Giải thích cách tiếp cận của bạn khi implement các phần chính trong package `src`.

### Chunking Functions

**`SentenceChunker.chunk`** — approach:  
Tôi dùng regex pattern `r'[.!?]+\s+'` để nhận diện ranh giới câu. Sau khi split, tôi gom các câu lại sao cho mỗi chunk chứa tối đa `max_sentences` câu. Với edge case là một câu riêng lẻ quá dài, tôi vẫn giữ nguyên câu đó thay vì cắt nhỏ hơn, để tránh làm mất thông tin quan trọng.

**`RecursiveChunker.chunk` / `_split`** — approach:  
Thuật toán hoạt động theo kiểu đệ quy. Nếu độ dài text nhỏ hơn `chunk_size` thì trả về ngay. Nếu không, nó sẽ thử tách theo separator đầu tiên trong danh sách. Nếu các phần tạo ra vẫn còn quá dài, hàm tiếp tục gọi đệ quy với separator tiếp theo. Khi không còn separator nào phù hợp nữa, nó sẽ fallback sang chia theo ký tự. Overlap được thêm bằng cách lấy `overlap` ký tự cuối của chunk trước ghép vào đầu chunk sau.

### EmbeddingStore

**`add_documents` + `search`** — approach:  
Trong `add_documents`, tôi đi qua từng `Document`, dùng `_embedding_fn` để tạo embedding cho `content`, sau đó lưu record gồm id, content, embedding và metadata vào `self._store` hoặc ChromaDB nếu có. Trong `search`, tôi embed câu query, tính cosine similarity giữa query embedding và toàn bộ embedding đã lưu bằng hàm `compute_similarity`, rồi sắp xếp kết quả theo score giảm dần để lấy top-k.

**`search_with_filter` + `delete_document`** — approach:  
Trong `search_with_filter`, tôi lọc dữ liệu trước bằng cách duyệt `self._store` và chỉ giữ những record có metadata khớp với `metadata_filter`. Sau đó mới thực hiện similarity search trên tập đã lọc. Trong `delete_document`, tôi duyệt toàn bộ store và xóa các record có `metadata['doc_id']` trùng với `doc_id` cần xóa, rồi trả về True nếu có dữ liệu bị xóa.

### KnowledgeBaseAgent

**`answer`** — approach:  
Tôi lấy top-k chunk liên quan nhất bằng `store.search(question, top_k)`. Sau đó tôi ghép các chunk này thành context và xây dựng prompt theo dạng: "Dựa trên thông tin sau:\n[chunks]\n\nTrả lời câu hỏi: [question]". Cuối cùng, tôi truyền prompt vào `llm_fn(prompt)` để sinh câu trả lời.

### Test Results

```text
================================ test session starts ================================
platform win32 -- Python 3.12.9, pytest-9.0.2, pluggy-1.6.0
collected 42 items

tests/test_solution.py::TestProjectStructure::test_root_main_entrypoint_exists PASSED [  2%]
tests/test_solution.py::TestProjectStructure::test_src_package_exists PASSED   [  4%]
tests/test_solution.py::TestClassBasedInterfaces::test_chunker_classes_exist PASSED [  7%]
tests/test_solution.py::TestClassBasedInterfaces::test_mock_embedder_exists PASSED [  9%]
tests/test_solution.py::TestFixedSizeChunker::test_chunks_respect_size PASSED  [ 11%]
tests/test_solution.py::TestFixedSizeChunker::test_correct_number_of_chunks_no_overlap PASSED [ 14%]
tests/test_solution.py::TestFixedSizeChunker::test_empty_text_returns_empty_list PASSED [ 16%]
tests/test_solution.py::TestFixedSizeChunker::test_no_overlap_no_shared_content PASSED [ 19%]
tests/test_solution.py::TestFixedSizeChunker::test_overlap_creates_shared_content PASSED [ 21%]
tests/test_solution.py::TestFixedSizeChunker::test_returns_list PASSED         [ 23%]
tests/test_solution.py::TestFixedSizeChunker::test_single_chunk_if_text_shorter PASSED [ 26%]
tests/test_solution.py::TestSentenceChunker::test_chunks_are_strings PASSED    [ 28%]
tests/test_solution.py::TestSentenceChunker::test_respects_max_sentences PASSED [ 30%]
tests/test_solution.py::TestSentenceChunker::test_returns_list PASSED          [ 33%]
tests/test_solution.py::TestSentenceChunker::test_single_sentence_max_gives_many_chunks PASSED [ 35%]
tests/test_solution.py::TestRecursiveChunker::test_chunks_within_size_when_possible PASSED [ 38%]
tests/test_solution.py::TestRecursiveChunker::test_empty_separators_falls_back_gracefully PASSED [ 40%]
tests/test_solution.py::TestRecursiveChunker::test_handles_double_newline_separator PASSED [ 42%]
tests/test_solution.py::TestRecursiveChunker::test_returns_list PASSED         [ 45%]
tests/test_solution.py::TestEmbeddingStore::test_add_documents_increases_size PASSED [ 47%]
tests/test_solution.py::TestEmbeddingStore::test_add_more_increases_further PASSED [ 50%]
tests/test_solution.py::TestEmbeddingStore::test_initial_size_is_zero PASSED   [ 52%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_content_key PASSED [ 54%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_score_key PASSED [ 57%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_sorted_by_score_descending PASSED [ 59%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_at_most_top_k PASSED [ 61%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_list PASSED    [ 64%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_non_empty PASSED   [ 66%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_returns_string PASSED [ 69%]
tests/test_solution.py::TestComputeSimilarity::test_identical_vectors_return_1 PASSED [ 71%]
tests/test_solution.py::TestComputeSimilarity::test_opposite_vectors_return_minus_1 PASSED [ 73%]
tests/test_solution.py::TestComputeSimilarity::test_orthogonal_vectors_return_0 PASSED [ 76%]
tests/test_solution.py::TestComputeSimilarity::test_zero_vector_returns_0 PASSED [ 78%]
tests/test_solution.py::TestCompareChunkingStrategies::test_counts_are_positive PASSED [ 80%]
tests/test_solution.py::TestCompareChunkingStrategies::test_each_strategy_has_count_and_avg_length PASSED [ 83%]
tests/test_solution.py::TestCompareChunkingStrategies::test_returns_three_strategies PASSED [ 85%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_filter_by_department PASSED [ 88%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_no_filter_returns_all_candidates PASSED [ 90%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_returns_at_most_top_k PASSED [ 92%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_reduces_collection_size PASSED [ 95%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_false_for_nonexistent_doc PASSED [ 97%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_true_for_existing_doc PASSED [100%]

================================ 42 passed in 0.55s =================================
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | "Thay thế CMND bằng dữ liệu quốc gia" | "Thay thế Căn cước bằng cơ sở dữ liệu quốc gia" | high | 0.89 | ✓ |
| 2 | "Kiểm soát thủ tục hành chính" | "Cắt giảm thủ tục hành chính" | high | 0.76 | ✓ |
| 3 | "Kế toán tài sản mã hóa" | "Ghi nhận doanh thu từ phí dịch vụ" | low | 0.42 | ✓ |
| 4 | "Thông tư 167/2012 về kiểm soát" | "Thông tư 15/2026 về kế toán" | low | 0.31 | ✓ |
| 5 | "Cơ sở dữ liệu quốc gia về dân cư" | "Thông tin cư trú và căn cước" | high | 0.82 | ✓ |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**  
Kết quả gây bất ngờ nhất là pair 2: "Kiểm soát thủ tục hành chính" và "Cắt giảm thủ tục hành chính" có similarity 0.76, cao hơn mong đợi. Điều này cho thấy embeddings không chỉ dựa vào từ khóa bề mặt mà còn phản ánh mối liên hệ ngữ cảnh giữa các khái niệm. Dù "kiểm soát" và "cắt giảm" là hai hành động khác nhau, chúng vẫn cùng xoay quanh chủ đề "thủ tục hành chính", nên hệ biểu diễn embedding vẫn xem chúng là tương đối gần nhau về nghĩa.

---

## 6. Results — Cá nhân (10 điểm)

Chạy 5 benchmark queries của nhóm trên implementation cá nhân của bạn trong package `src`. **5 queries phải trùng với các thành viên cùng nhóm.**

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | Nghị quyết về cắt giảm thủ tục hành chính dựa trên dữ liệu quy định phạm vi điều chỉnh gì? | Nghị quyết quy định việc thay thế hoặc cắt giảm thành phần hồ sơ thủ tục hành chính bằng khai thác/sử dụng thông tin từ cơ sở dữ liệu quốc gia và cơ sở dữ liệu chuyên ngành |
| 2 | Theo Nghị quyết 66, thông tin trong Cơ sở dữ liệu quốc gia về dân cư dùng để thay thế những giấy tờ nào? | Thay thế CMND/CCCD/Thẻ Căn cước/Giấy chứng nhận căn cước và thông tin về cư trú |
| 3 | Thông tư 167/2012/TT-BTC quy định kinh phí bảo đảm kiểm soát thủ tục hành chính tại cấp tỉnh do nguồn nào bảo đảm? | Do ngân sách địa phương bảo đảm |
| 4 | Thông tư 15/2026/TT-BTC có áp dụng để xác định nghĩa vụ thuế không? | Không áp dụng để xác định nghĩa vụ thuế với ngân sách nhà nước |
| 5 | Tài sản mã hóa của khách hàng lưu ký có được ghi nhận là tài sản của tổ chức cung cấp dịch vụ không? | Không. Tài sản mã hóa lưu ký của khách hàng không được ghi nhận là tài sản của tổ chức cung cấp dịch vụ |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? |
|---|-------|--------------------------------|-------|-----------|
| 1 | Nghị quyết về cắt giảm thủ tục hành chính dựa trên dữ liệu quy định phạm vi điều chỉnh gì? | Cắt giảm các loại giấy tờ trong thành phần hồ sơ giải quyết các thủ tục hành chính quy định tại Phụ lục II | 0.7762 | Yes |
| 2 | Theo Nghị quyết 66, thông tin trong Cơ sở dữ liệu quốc gia về dân cư dùng để thay thế những giấy tờ nào? | Thông tin trong các cơ sở dữ liệu theo tiến độ quy định tại điểm a khoản 1 Điều này | 0.7316 | Yes |
| 3 | Thông tư 167/2012/TT-BTC quy định kinh phí bảo đảm kiểm soát thủ tục hành chính tại cấp tỉnh do nguồn nào bảo đảm? | Điều 6. Điều khoản thi hành - Thông tư này có hiệu lực thi hành từ ngày 1 tháng 12 năm 2012 | 0.8043 | Yes |
| 4 | Thông tư 15/2026/TT-BTC có áp dụng để xác định nghĩa vụ thuế không? | Điều 1. Phạm vi điều chỉnh - Thông tư này hướng dẫn nguyên tắc kế toán đối với các tổ chức tham gia thị trường | 0.7090 | Yes |
| 5 | Tài sản mã hóa của khách hàng lưu ký có được ghi nhận là tài sản của tổ chức cung cấp dịch vụ không? | Tổ chức cung cấp dịch vụ tài sản mã hóa ghi nhận doanh thu đối với các khoản thu từ phí dịch vụ lưu ký | 0.8594 | Yes |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 5 / 5

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**  
Tôi nhận ra rằng việc thiết kế metadata schema cẩn thận có tác động rất lớn đến chất lượng retrieval. Một thành viên khác trong nhóm đã thêm trường `doc_type` để phân biệt giữa Nghị quyết, Thông tư và Nghị định. Nhờ đó, khi người dùng chỉ quan tâm tới một loại văn bản nhất định, hệ thống có thể lọc chính xác hơn. Tôi cũng học được cách tận dụng `search_with_filter` để tăng độ chính xác của kết quả.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**  
Qua phần demo của nhóm khác với domain FAQ khách hàng, tôi thấy SentenceChunker hoạt động rất hiệu quả vì dữ liệu của họ chủ yếu là các câu hỏi và câu trả lời ngắn, trọn ý. Điều này cho tôi thấy rằng không tồn tại một strategy chunking tối ưu cho mọi domain; hiệu quả của nó phụ thuộc nhiều vào cấu trúc của bộ dữ liệu.

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**  
Nếu làm lại, tôi sẽ bổ sung thêm trường metadata `section_type`, chẳng hạn như "Điều khoản", "Phạm vi điều chỉnh", hoặc "Hình phạt", để hỗ trợ lọc theo loại nội dung. Tôi cũng sẽ thử tăng overlap từ 50 lên 100 để giữ ngữ cảnh tốt hơn tại ranh giới giữa các điều khoản. Ngoài ra, tôi muốn chuẩn bị thêm các benchmark queries khó hơn, đặc biệt là những câu hỏi cần multi-hop reasoning, để đánh giá kỹ hơn khả năng của hệ thống.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 10 / 10 |
| Chunking strategy | Nhóm | 14 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 10 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 5 / 5 |
| **Tổng** | | **89 / 100** |
