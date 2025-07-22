# Search semantic vector instantly


Java source sample:

```java
public class InstanceSearchTest extends BaseTest {

    public static float[] generateRandomVector() {
        Random random = new Random();
        float[] vector = new float[128];
        for (int i = 0; i < vector.length; i++) {
            vector[i] = random.nextFloat();
        }
        return vector;
    }
    
    public static ArrayList<float[]> generateRandomVectors(int numVectors) {
        Random random = new Random();
        ArrayList<float[]> vectors = new ArrayList<>();
        for (int i = 0; i < numVectors; i++) {
            float[] vector = new float[128];
            for (int j = 0; j < vector.length; j++) {
                vector[j] = random.nextFloat();
            }
            vectors.add(vector);
        }
        return vectors;
    }

    @Test
    public void testInstanceSearch() {

        try (PythonInterpreter interpreter = new PythonInterpreter(config)) {
            interpreter.exec("from titan.tbrane.services import tbrane_multi_tasking");

            float[] queryVector = generateRandomVector();
            ArrayList<float[]> inputVectors = generateRandomVectors(5);

            ArrayList<HashMap<String, Object>> jobs = new ArrayList<>();

            // Job 1: Deduplicate vectors
            jobs.add(
                JobBuilder.job()
                    .task("querying")
                    .action("instance_search")
                    .kwargs(k -> {
                        k.put("vectors", inputVectors);
                        k.put("query_vector", queryVector);
                        k.put("limit", 3);
                        k.put("metric", "cosine_similarity");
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

Giải thích tham số:

- *vectors*: Array of input vectors (make sure vectors have the same length)
- *query_vector*: A query vector (float 32).
- *limit*: int (limit the search results, if limit=null then return all vectors)
- *metric*: String, 2 types: "euclidean" or "cosine_similarity"

