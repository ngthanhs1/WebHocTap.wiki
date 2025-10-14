# User Story 11

## CRUD
* Người dùng có thể tạo, xem, chỉnh sửa và xóa dữ liệu (như người dùng, chủ đề, câu hỏi, v.v.) trong hệ thống học tập.
* Laravel hỗ trợ toàn bộ các thao tác này thông qua Controller, Model, và Blade Template.
### Create
* Sử dụng CSRF Token (@csrf) để phòng chống tấn công Cross-Site Request Forgery.
* Áp dụng Validation để kiểm tra dữ liệu trước khi thêm vào cơ sở dữ liệu.
```
public function create(Request $request)
    {
        // Nếu có topic_id, hiển thị form thêm câu hỏi cho chủ đề đó
        if ($request->has('topic_id')) {
            $topic = Topic::where('id', $request->topic_id)
                         ->where('user_id', auth()->user()->usergmail)
                         ->firstOrFail();
            return view('questions.create', compact('topic'));
        }
        
        // Nếu không có topic_id, hiển thị trang tạo câu hỏi thông thường
        return view('cauhoi');
    }
```
### Read
* Dữ liệu được lấy bằng phương thức all() hoặc paginate() của Eloquent.
* Ví dụ: xem danh sách người dùng, chủ đề, câu hỏi, v.v.
```
public function index()
    {
        $topics = Topic::where('user_id', auth()->id())
            ->latest()->get();

        return view('topics.index', compact('topics'));
    }
```
### Edit-> @CSRF,userValidate

```
public function edit(Question $question)
    {
        abort_unless($question->topic->user_id === auth()->id(), 403);
        
        $question->load('choices');
        return view('questions.edit', compact('question'));
    }

    // Cập nhật câu hỏi
    public function update(Request $request, Question $question)
    {
```
### Update
* Khi người dùng muốn chỉnh sửa thông tin, Laravel yêu cầu CSRF token để đảm bảo an toàn.
* Kết hợp validation để kiểm tra dữ liệu hợp lệ trước khi lưu.
```
// Cập nhật câu hỏi
    public function update(Request $request, Question $question)
    {
        abort_unless($question->topic->user_id === auth()->id(), 403);

        $data = $request->validate([
            'content' => ['required','string'],
            'choices' => ['required','array','min:2'],
            'choices.*.content'    => ['required','string'],
            'choices.*.is_correct' => ['required','boolean'],
        ]);

        // phải có đúng 1 đáp án đúng
        $correctCount = collect($data['choices'])->where('is_correct', true)->count();
        if ($correctCount !== 1) {
            return back()->withErrors(['choices' => 'Mỗi câu hỏi phải có đúng 1 đáp án đúng.'])
                         ->withInput();
        }

        // Cập nhật câu hỏi
        $question->update(['content' => $data['content']]);

        // Xóa các đáp án cũ và tạo mới
        $question->choices()->delete();
        foreach ($data['choices'] as $c) {
            $question->choices()->create([
                'content'    => $c['content'],
                'is_correct' => (bool) $c['is_correct'],
            ]);
        }

        return redirect()->route('topics.show', $question->topic)
            ->with('ok', 'Đã cập nhật câu hỏi thành công!');
    }
```
## Delete
* Laravel yêu cầu xác nhận @csrf và dùng phương thức DELETE.
```
// Xóa chủ đề
    public function destroy(Topic $topic)
    {
        abort_unless($topic->user_id === auth()->user()->usergmail, 403);

        // Xóa tất cả questions và choices liên quan
        foreach ($topic->questions as $question) {
            $question->choices()->delete();
        }
        $topic->questions()->delete();
        $topic->delete();

        return redirect()->route('trangchinh')
            ->with('ok', 'Đã xóa chủ đề thành công!');
    }
```
# User Story 12

## Authentication
* Dự án sử dụng xác thực (authentication) để quản lý việc đăng nhập và đăng xuất của người dùng.
*  An toan  sesesion
* user-> validation
* User}Validation: fontend validation( chua hop le,emmail chua hop le
* Backend Validation(username da ton tai)