# User Story 14: Phát triển Resfful API trong Lavarel
# User Story 15: API Controller
## Miêu tả
#### RESTful API là kiến trúc giúp hệ thống giao tiếp với nhau thông qua giao thức HTTP, sử dụng các phương thức như GET, POST, PUT, PATCH, DELETE để thao tác dữ liệu (CRUD).
#### Mỗi tài nguyên (resource) như user, product, order... được đại diện bởi một URL duy nhất (endpoint).

* GET /api/products → lấy danh sách sản phẩm

* POST /api/products → thêm sản phẩm mới

* GET /api/products/1 → xem chi tiết sản phẩm có id=1

* PUT /api/products/1 → cập nhật toàn bộ sản phẩm

* DELETE /api/products/1 → xóa sản phẩm

## Code
#### Api của Topics
```
public function index()
    {
        $topics = \App\Models\Topic::all();
        return response()->json($topics);
    }
```
#### Api của Questions
```
public function index()
    {
        $questions = Question::with('choices')->get();
        return response()->json($questions);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $data = $request->validate([
            'topic_id' => ['required','integer','exists:topics,id'],
            'content'  => ['required','string','max:1000'],
            'choices'  => ['nullable','array'],
            'choices.*.content' => ['required_with:choices','string','max:1000'],
            'choices.*.is_correct' => ['nullable','boolean'],
        ]);

        $question = Question::create([
            'topic_id' => $data['topic_id'],
            'content'  => $data['content'],
        ]);

        if (!empty($data['choices'])) {
            foreach ($data['choices'] as $choiceData) {
                $question->choices()->create([
                    'content' => $choiceData['content'],
                    'is_correct' => (bool)($choiceData['is_correct'] ?? false),
                ]);
            }
        }

        return response()->json($question->load('choices'), 201);
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id)
    {
        $question = Question::with('choices')->find($id);
        if (!$question) {
            return response()->json(['error' => 'Question not found'], 404);
        }
        return response()->json($question);
    }
```
#### Api của Choices
```
public function index()
    {
        $choices = Choice::all();
        return response()->json($choices);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $data = $request->validate([
            'question_id' => ['required','integer','exists:questions,id'],
            'content' => ['required','string','max:1000'],
            'is_correct' => ['nullable','boolean'],
        ]);

        $choice = Choice::create([
            'question_id' => $data['question_id'],
            'content' => $data['content'],
            'is_correct' => (bool)($data['is_correct'] ?? false),
        ]);

        return response()->json($choice, 201);
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id)
    {
        $choice = Choice::find($id);
        if (!$choice) {
            return response()->json(['error' => 'Choice not found'], 404);
        }
        return response()->json($choice);
    }
```
#### IPA Cotroller
![alt](https://github.com/ngthanhs1/WebHocTap/blob/main/img/api.png)
## Demo

#### Demo của API hiện thị
![alt](https://github.com/ngthanhs1/WebHocTap/blob/main/img/apiTop.png)

![alt](https://github.com/ngthanhs1/WebHocTap/blob/main/img/apiQues.png)

![alt](https://github.com/ngthanhs1/WebHocTap/blob/main/img/apichoi.png)
