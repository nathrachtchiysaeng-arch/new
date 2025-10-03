// api/ai-coach.js

// นี่คือฟังก์ชันที่จะสร้างโปรแกรมฝึกซ้อมตามข้อมูลที่ได้รับ
const generateProgram = (age, position, weakness) => {
    let program = `
    สวัสดีครับ! ผมโค้ช AI ของคุณ
    นี่คือโปรแกรมฝึกซ้อมเฉพาะตัวที่สร้างขึ้นสำหรับคุณ
    
    ข้อมูลของคุณ:
    - อายุ: ${age} ปี
    - ตำแหน่ง: ${position === 'goalkeeper' ? 'ผู้รักษาประตู' : position === 'defender' ? 'กองหลัง' : position === 'midfielder' ? 'กองกลาง' : position === 'forward' ? 'กองหน้า' : 'ไม่ระบุ'}
    - จุดอ่อนที่ต้องการพัฒนา: ${weakness}
    
    --------------------------------------------------
    
    โปรแกรมฝึกซ้อม 3 ขั้นตอน:
    
    1. วอร์มอัพ (10-15 นาที)
    - วิ่งเบาๆ รอบสนาม 2 รอบ
    - ยืดเหยียดกล้ามเนื้อส่วนขาและแกนกลางลำตัว
    - ทำท่า Side Shuffles และ High Knees เพื่อเพิ่มความคล่องตัว
    
    2. การฝึกซ้อมหลัก (30-45 นาที)
    - ${weakness.includes('ความเร็ว') || weakness.includes('ความคล่องตัว') ? 'เน้นการฝึกวิ่งแบบ Interval Training และฝึกซ้อมกรวยเพื่อเพิ่มความคล่องตัว' : ''}
    - ${weakness.includes('ยิงประตู') ? 'ฝึกยิงประตูจากหลายระยะและหลายมุม เพื่อเพิ่มความแม่นยำ' : ''}
    - ${weakness.includes('การจ่ายบอล') ? 'เน้นการฝึกจ่ายบอลสั้น-ยาว และการจ่ายบอลด้วยข้างเท้าด้านในที่แม่นยำ' : ''}
    - ${weakness.includes('ความแข็งแกร่ง') ? 'ฝึกซ้อมความแข็งแกร่งของร่างกายด้วยท่า Squats, Lunges และ Plank' : ''}
    - ${weakness.includes('การเลี้ยงบอล') ? 'ฝึกเลี้ยงบอลแบบซิกแซกผ่านกรวยและใช้เท้าทั้งสองข้าง' : ''}
    - ${weakness.includes('ตำแหน่ง') ? `ฝึกซ้อมในสถานการณ์การเล่นจริงตามตำแหน่ง ${position === 'goalkeeper' ? 'ผู้รักษาประตู' : position === 'defender' ? 'กองหลัง' : position === 'midfielder' ? 'กองกลาง' : 'กองหน้า'}` : ''}
    
    3. คูลดาวน์ (5-10 นาที)
    - วิ่งเหยาะๆ และยืดเหยียดกล้ามเนื้อแบบค้างไว้ (Static Stretching)
    
    --------------------------------------------------
    
    เคล็ดลับจากโค้ช:
    "การฝึกซ้อมที่สม่ำเสมอคือหัวใจสำคัญของการพัฒนา อย่าท้อถอยและพยายามทำตามโปรแกรมนี้อย่างน้อยสัปดาห์ละ 3 ครั้ง!"
    `;

    return program;
};

export default async function handler(request, response) {
    if (request.method !== 'POST') {
        return response.status(405).json({ message: 'Method Not Allowed' });
    }

    try {
        const { age, position, weakness } = request.body;

        if (!age || !position || !weakness) {
            return response.status(400).json({ message: 'กรุณาส่งข้อมูลให้ครบถ้วน' });
        }

        const personalizedProgram = generateProgram(age, position, weakness);
        
        return response.status(200).json({ program: personalizedProgram });
        
    } catch (error) {
        console.error(error);
        return response.status(500).json({ message: 'เกิดข้อผิดพลาดในการสร้างโปรแกรม' });
    }
}