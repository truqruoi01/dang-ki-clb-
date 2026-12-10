
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Đăng ký thành viên CLB</title>
</head>
<body>

<h2 align="center">ĐĂNG KÝ THÀNH VIÊN CÂU LẠC BỘ</h2>

<form>
    Họ và tên:
    <input type="text" name="hoten"><br><br>

    Ngày sinh:
    <input type="date" name="ngaysinh"><br><br>

    Giới tính:
    <input type="radio" name="gioitinh"> Nam
    <input type="radio" name="gioitinh"> Nữ
    <br><br>

    Lớp:
    <input type="text" name="lop"><br><br>

    Email:
    <input type="email" name="email"><br><br>

    Số điện thoại:
    <input type="tel" name="sdt"><br><br>

    Chọn câu lạc bộ:
    <select name="clb">
        <option>Bóng chuyền</option>
        <option>Bóng đá</option>
        <option>Âm nhạc</option>
        <option>Tin học</option>
    </select>
    <br><br>

    Nội dung đăng ký:<br>
    <textarea name="noidung" rows="10" cols="60"></textarea>
    <br><br>

    <input type="submit" value="Đăng ký">
    <input type="reset" value="Nhập lại">

</form>

</body>
</html>
