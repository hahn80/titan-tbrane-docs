# Slumber Chunk with Ollama


This function is used to chunk text with Ollama server.


```JAVA
public class SlumberChunkTest extends BaseTest {

    @Test
    public void testSlumberChunk() {

        try (PythonInterpreter interpreter = new PythonInterpreter(config)) {
            interpreter.exec("from titan.tbrane.services import tbrane_multi_tasking");

            String separatorString = "✄";
            String text = "Ủy viên Bộ Chính trị, Thủ tướng Chính phủ Phạm Minh Chính vừa ký Chỉ thị số 07/CT-TTg đẩy mạnh triển khai Đề án phát triển ứng dụng dữ liệu về dân cư, định danh và xác thực điện tử phục vụ chuyển đổi số quốc gia. Thủ tướng Chính phủ giao Bộ Tài chính xây dựng Kế hoạch đẩy mạnh triển khai Chỉ thị 18/CT-TTg ngày 30.5.2023 của Thủ tướng Chính phủ phục vụ phát triển thương mại điện tử, chống thất thu thuế, đảm bảo an ninh tiền tệ, gắn trách nhiệm cụ thể từng bộ ngành để tổ chức triển khai thực hiện, hoàn thành trong tháng 3.2025. Xây dựng, tham mưu Chính phủ trình Quốc hội ban hành Nghị quyết quy định về cơ chế đặc thù đầu tư, đầu tư công, mua sắm công các sản phẩm, dịch vụ số để thúc đẩy mạnh mẽ chuyển đổi số quốc gia giai đoạn 2025-2030, báo cáo Chính phủ trong tháng 5.2025.";
            //String text = "Chapter 1: Introduction The world of natural language processing has evolved dramatically over the past decade. Machine learning models have become increasingly sophisticated, enabling new applications and use cases that were previously impossible. Chapter 2: Text Chunking Text chunking is a fundamental preprocessing step in many NLP applications. It involves dividing large documents into smaller, manageable pieces while preserving semantic coherence. This process is crucial for applications like RAG systems, document analysis, and information retrieval. The SlumberChunker represents an innovative approach to text chunking. Unlike traditional methods that rely solely on static rules or simple token counts, it leverages AI to make intelligent decisions about where to split text. This AI-driven approach can better understand context and maintain semantic boundaries. Chapter 3: Implementation Details The chunker works by first creating candidate splits using recursive rules. These candidates are then processed by an AI model that determines the optimal split points based on semantic coherence. The process continues iteratively until the entire document is processed. Chapter 4: Performance Considerations When dealing with large documents, performance becomes a critical factor. The SlumberChunker includes optimizations like batch processing and configurable chunk sizes to balance accuracy with processing speed. Chapter 5: Conclusion The SlumberChunker demonstrates how AI can enhance traditional text processing tasks. By combining rule-based preprocessing with intelligent decision-making, it achieves better results than purely algorithmic approaches.";
            
            ArrayList<HashMap<String, Object>> jobs = new ArrayList<>();

            // Job 1: Deduplicate vectors
            jobs.add(
                JobBuilder.job()
                    .task("vending")
                    .action("slumber_chunk")
                    .kwargs(k -> {
                        k.put("model_name", "qwen3:1.7b");
                        k.put("host_url", "http://localhost:11434");
                        k.put("text", text);
                        k.put("chunk_size", 2048);
                        k.put("tokenizer", "NlpHUST/gpt2-vietnamese");
                        //k.put("tokenizer", "gpt2");
                        k.put("api_key", "abc-domain");
                        k.put("secret_key", "abc123456");
                    })
                    .build()
            );
            
            long startTime = System.currentTimeMillis();
            Object result = interpreter.invoke("tbrane_multi_tasking", jobs);
            long endTime = System.currentTimeMillis();

            logger.info("Testing time: " + (endTime - startTime) + " ms");
            logger.info("Returned object: " + String.valueOf(result));

        } catch (Exception e) {
            e.printStackTrace();
            Assertions.fail("Python interpreter failed: " + e.getMessage());
        }
    }

}
```

Notice: For Vietnamese use the tokenizer "NlpHUST/gpt2-vietnamese" and for English use "gpt2"
The output is a string that can be split by separatorString = "✄"; to get the content of each chunk.




